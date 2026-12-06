# Reference: Services

The stack is six Compose services defined in `docker-compose.yaml`.

## Service inventory

| Service | Image / build | Host ports | Internal | Role |
|---|---|---|---|---|
| `keycloak` | `quay.io/keycloak/keycloak:26.0` | `8080:8080` | — | OIDC provider, realm import (`start-dev --import-realm`), JWKS |
| `minio` | `minio/minio:latest` | `9000:9000`, `9001:9001` | — | S3 API (`:9000`) + STS; admin console (`:9001`) |
| `minio-init` | `minio/mc:latest` | — | — | One-shot job: creates `user-files` bucket + `user-folder-policy` |
| `react-web` | build `./react-web` (multi-stage: `node:22-alpine` → `nginx:1.27-alpine`) | — | `80` | Serves the SPA; reverse-proxies `/apps`, `/run`, `/run_sse` to adk-server |
| `adk-server` | build `./adk-server` (`python:3.12-slim`) | — | `8000` | FastAPI + Google ADK agent; `AuthInjectMiddleware`; uvicorn |
| `oauth2-proxy` | `quay.io/oauth2-proxy/oauth2-proxy:v7.7.1` | `4180:4180` | — | **Only public entry point.** Session cookie, OIDC flow, identity header injection |

**Exposed host ports:** `4180` (app), `8080` (Keycloak), `9000` (MinIO API), `9001` (MinIO console). `adk-server` and `react-web` are deliberately not published — see [Harden for production](../how-to/harden-for-production.md#3-network-exposure).

## Dependencies & startup order

```text
keycloak  (healthcheck: TCP 127.0.0.1:8080, 5s interval, 20 retries)
   └─▶ minio  (waits: keycloak healthy)
          └─▶ minio-init  (waits: minio started; retries `mc alias set` until ready)
                 ├─▶ adk-server  (waits: minio-init)
                 │      └─▶ react-web  (waits: adk-server)
                 └─▶ oauth2-proxy  (waits: keycloak healthy + react-web + adk-server)
```

| Edge | Condition | Purpose |
|---|---|---|
| keycloak → minio | `service_healthy` | MinIO needs the OIDC discovery document at boot to enable STS |
| minio → minio-init | start | Bucket + policy must exist before the agent runs |
| minio-init → adk-server | start | Agent refuses to serve without the bucket/policy in place |
| adk-server → react-web | start | nginx must have its upstream up (also re-resolved dynamically — see [SSE streaming](../explanation/streaming.md)) |
| all → oauth2-proxy | keycloak healthy + apps started | Proxy would 502 or fail OIDC otherwise |

`minio-init` **exits 0 by design** (`exit 0` at the end of its entrypoint) — it is a job, not a daemon.

## Configuration mounts vs builds

| File | Consumed by | Mechanism |
|---|---|---|
| `.env` | `adk-server` | compose `env_file` + `environment` passthrough |
| `docker-compose.yaml` | all | env blocks, port maps, build contexts |
| `oauth2-proxy.cfg` | `oauth2-proxy` | read-only bind mount (edit + `restart`, no rebuild) |
| `keycloak/my-realm.json` | `keycloak` | read-only bind mount into `/opt/keycloak/data/import/` |
| `user-folder-policy.json` | `minio-init` | read-only bind mount into `/policies/` |
| `adk-server/*` | `adk-server` | image build (`COPY . /app`) |
| `react-web/*` (incl. `nginx.conf`) | `react-web` | image build (two-stage) |

## Volumes

| Volume | Mount | Contents |
|---|---|---|
| `minio_data` | `/data` in `minio` | All S3 objects (`user-files/*`) |

Keycloak, ADK sessions, and the frontend have **no persistent volumes** — see [Run and manage the stack](../how-to/run-and-manage-the-stack.md#data-and-persistence).

## Networks

All services join the single default Compose network and reach each other by service name:

| From → To | Address |
|---|---|
| oauth2-proxy → react-web | `http://react-web:80` |
| react-web (nginx) → adk-server | `http://adk-server:8000` (re-resolved via `resolver 127.0.0.11`) |
| adk-server → MinIO (internal ops) | `minio:9000` (`MINIO_ENDPOINT`) |
| adk-server → MinIO (presigned URLs) | `localhost:9000` (`MINIO_PUBLIC_ENDPOINT`, browser-reachable) |
| adk-server → Keycloak (JWKS) | `http://keycloak:8080/realms/my-realm/protocol/openid-connect/certs` |
| minio → Keycloak (OIDC discovery) | `http://keycloak:8080/realms/my-realm/.well-known/openid-configuration` |
| browser → everything | `localhost:4180` (app), `:8080` (login), `:9000`/`:9001` (MinIO) |

## Environment variables (service-level)

Set in `docker-compose.yaml` unless noted. Full tables with defaults: [Configuration](configuration.md).

- **keycloak:** `KC_BOOTSTRAP_ADMIN_USERNAME`, `KC_BOOTSTRAP_ADMIN_PASSWORD`
- **minio:** `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD`, `MINIO_IDENTITY_OPENID_CONFIG_URL`, `MINIO_IDENTITY_OPENID_CLIENT_ID`, `MINIO_IDENTITY_OPENID_ROLE_POLICY`
- **adk-server:** `GOOGLE_GENAI_API_KEY` (from `.env`), `MINIO_ENDPOINT`, `MINIO_PUBLIC_ENDPOINT`, `MINIO_USE_SSL`, `MINIO_BUCKET`, `MINIO_ROLE_ARN`, `REQUIRE_JWT_SIGNATURE`, `KEYCLOAK_JWKS_URL`, `KEYCLOAK_AUDIENCE`, `KEYCLOAK_ISSUER`
- **oauth2-proxy:** none — all config is in `oauth2-proxy.cfg` (mounted)

## Container commands

| Service | Command |
|---|---|
| keycloak | `start-dev --import-realm` |
| minio | `server /data --console-address ":9001"` |
| minio-init | `sh -c` script: wait for `mc alias` → `mc mb --ignore-existing local/user-files` → `mc admin policy create ... \|\| true` → `exit 0` |
| react-web | `nginx -g "daemon off;"` (build runs `npm ci && npm run build`) |
| adk-server | `uvicorn main:app --host 0.0.0.0 --port 8000` |
| oauth2-proxy | `--config=/etc/oauth2-proxy/oauth2-proxy.cfg` |
