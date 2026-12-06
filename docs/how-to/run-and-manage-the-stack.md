# How to run and manage the stack

Day-to-day operations for the six-service Docker Compose stack.

- **Start:** `docker compose up --build -d`
- **Stop:** `docker compose down`
- **Reset all data:** `docker compose down -v` (removes the `minio_data` volume; Keycloak state resets anyway — see below)

---

## Start

```bash
docker compose up --build -d
```

- `--build` rebuilds the `adk-server` and `react-web` images — always use it after changing code, `requirements.txt`, `package.json`, or `nginx.conf`.
- Startup is health-gated: Keycloak must pass its TCP health check before MinIO starts, `minio-init` must finish before `adk-server` starts, and `oauth2-proxy` waits for Keycloak + both app containers. See [Services](../reference/services.md) for the full order.

Check status:

```bash
docker compose ps
```

`minio-init` exiting with code `0` is normal — it is a one-shot job that creates the bucket and IAM policy.

## Day-to-day commands

| Task | Command |
|---|---|
| Follow logs (all services) | `docker compose logs -f` |
| Follow one service | `docker compose logs -f adk-server` |
| Restart a service (no rebuild) | `docker compose restart adk-server` |
| Recreate one service (re-reads env/config) | `docker compose up -d adk-server` |
| Rebuild + recreate after a code change | `docker compose up --build -d adk-server` |
| Rebuild frontend after React changes | `docker compose up --build -d react-web` |
| Shell into a container | `docker compose exec adk-server bash` |
| Run a one-off job (e.g. `mc`) | `docker compose run --rm minio-init` *(edit the entrypoint first, or use the `mc` image directly)* |
| Stop everything | `docker compose down` |
| Stop and wipe storage | `docker compose down -v` |

## Rebuild notes

- **`adk-server` code change** (`main.py`, `my_agent/`): `docker compose up --build -d adk-server`. The Docker layer cache keeps `pip install` cached unless `requirements.txt` changes.
- **React change**: `docker compose up --build -d react-web`. The two-stage Dockerfile runs `npm ci && npm run build` (TypeScript is type-checked via `tsc -b`), then serves `dist/` from nginx.
- **`nginx.conf` change**: same command — the config is copied in at image build time, not mounted.
- **`oauth2-proxy.cfg` change**: the file is mounted read-only, so just `docker compose restart oauth2-proxy`.
- **`docker-compose.yaml` change**: `docker compose up -d` to recreate affected services.
- **`.env` change**: `docker compose up -d adk-server` (env is read at container create, not at build).

## Health checks and startup gates

| Service | Gate |
|---|---|
| keycloak | TCP connect to `127.0.0.1:8080`, every 5s, 20 retries — blocks MinIO and oauth2-proxy |
| minio | no explicit healthcheck; `minio-init` polls `mc alias set` until it succeeds |
| minio-init | must exit `0` (bucket + policy created) before `adk-server` starts |
| react-web, adk-server | `depends_on` service start only |
| oauth2-proxy | waits for keycloak healthy + react-web/adk-server started |

If the stack comes up in the wrong order (e.g. you stopped containers individually), the safest recovery is `docker compose up -d` — Compose re-evaluates dependencies — or a full `docker compose down && docker compose up -d`.

## Data and persistence

| Data | Where it lives | Survives `restart`? | Survives `down` + `up`? |
|---|---|---|---|
| MinIO objects (your files) | named volume `minio_data` | ✅ | ✅ until `down -v` |
| Keycloak realm, users, sessions | container writable layer (**no volume**) | ✅ | ❌ re-imported from `keycloak/my-realm.json` |
| ADK chat sessions | `adk-server` in-memory | ✅ | ❌ |
| React conversation id | browser `sessionStorage` (`adk_session_id`) | ✅ | ✅ (per tab) |
| OAuth2 Proxy session | encrypted cookie in the browser | ✅ | ✅ (cookie outlives containers) |

**Consequence:** any user you create in the Keycloak admin console is lost when containers are recreated. Persist realm changes in `keycloak/my-realm.json` — see [Configure Keycloak](configure-keycloak.md).

## Ports in use

Only four host ports are published: `4180` (app via proxy), `8080` (Keycloak), `9000` (MinIO API), `9001` (MinIO console). `adk-server:8000` and `react-web:80` are intentionally internal — see [Services](../reference/services.md).

If a port is occupied, change the left side of the mapping in `docker-compose.yaml` (e.g. `"4181:4180"`) **and** update `redirect_url` in `oauth2-proxy.cfg`, the Keycloak client's *Valid Redirect URIs*, and `ALLOWED_ORIGINS`.

## Verifying a healthy stack

```bash
docker compose ps                 # all services running
docker compose logs minio | grep "IAM Roles"   # STS role ARN printed at startup
```

Then open <http://localhost:4180> and send a test prompt. If anything fails, use [Troubleshoot](troubleshoot.md).
