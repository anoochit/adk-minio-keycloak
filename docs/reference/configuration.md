# Reference: Configuration

Every configuration surface in the repository: environment variables, config files, and their defaults. Values shown as *compose* come from `docker-compose.yaml`; *code default* values are what `main.py` / `agent.py` fall back to when the variable is unset.

---

## Repository layout of config files

| File | Purpose |
|---|---|
| `.env` | Secrets passed to `adk-server` (Gemini API key) |
| `docker-compose.yaml` | Service topology, env, ports, mounts |
| `oauth2-proxy.cfg` | OAuth2 Proxy: OIDC provider, cookies, upstream, header pass-through |
| `keycloak/my-realm.json` | Keycloak realm: client, users, claims, token lifetimes |
| `user-folder-policy.json` | MinIO IAM policy applied to STS sessions |
| `react-web/nginx.conf` | Static serving + ADK reverse proxy (SSE-safe) |
| `adk-server/requirements.txt` | Python deps: google-adk, boto3, minio, PyJWT, cryptography, fastapi, uvicorn |

---

## `.env`

| Variable | Required | Purpose |
|---|---|---|
| `GOOGLE_GENAI_API_KEY` | ✅ | Gemini API key. `main.py` bridges it to `GOOGLE_API_KEY` when neither `GOOGLE_API_KEY` nor `GEMINI_API_KEY` is set (this ADK build ignores `GOOGLE_GENAI_API_KEY` directly). |

Never commit `.env`.

## `adk-server` environment

### Identity / JWT validation

| Variable | Compose value | Code default | Purpose |
|---|---|---|---|
| `REQUIRE_JWT_SIGNATURE` | `"false"` | `false` | When `true`, `AuthInjectMiddleware` validates the JWT signature (RS256 via JWKS), `aud`, and `iss` before accepting the request. |
| `KEYCLOAK_JWKS_URL` | `http://keycloak:8080/realms/my-realm/protocol/openid-connect/certs` | same | JWKS endpoint for signature validation (must be reachable from the container). |
| `KEYCLOAK_AUDIENCE` | `"account"` | `adk-minio-client` | Expected `aud` claim when validation is on. Must match a value actually present in your tokens (realm audience mapper adds `adk-minio-client`). |
| `KEYCLOAK_ISSUER` | `http://localhost:8080/realms/my-realm` | `http://keycloak:8080/realms/my-realm` | Expected `iss` claim when validation is on. |
| `ALLOWED_ORIGINS` | *(not set → code default)* | `http://localhost:4180,http://127.0.0.1:4180,http://localhost:5173,http://127.0.0.1:5173` | Comma-separated origins accepted by both ADK's origin gate and the CORS middleware. |

### MinIO

| Variable | Compose value | Code default | Purpose |
|---|---|---|---|
| `MINIO_ENDPOINT` | `minio:9000` | `localhost:9000` | Internal S3/STS endpoint used for all backend operations. |
| `MINIO_PUBLIC_ENDPOINT` | `localhost:9000` | `localhost:9000` | Browser-reachable endpoint used **only** to mint presigned URLs (dual-client pattern). |
| `MINIO_USE_SSL` | `"false"` | `false` | TLS to MinIO (applies to both clients). |
| `MINIO_BUCKET` | `user-files` | `user-files` | Bucket name. |
| `MINIO_ROLE_ARN` | `arn:minio:iam:::role/ivd6H_TwNAxH9YkB81tz8yJe_Jk` | same | **Must** be the exact role MinIO generates from `MINIO_IDENTITY_OPENID_ROLE_POLICY`; partition is `minio`, not `aws`. Read from `docker compose logs minio \| grep "IAM Roles"`. |

### Model / process

| Variable | Value | Purpose |
|---|---|---|
| `GOOGLE_GENAI_API_KEY` | from `.env` | Bridged to `GOOGLE_API_KEY` at import time in `main.py` (only if neither `GOOGLE_API_KEY` nor `GEMINI_API_KEY` is set). |
| *(no env)* | — | The model name (`gemini-3.5-flash`), agent name (`minio_assistant`), tools, and instruction are hard-coded in `adk-server/my_agent/agent.py`. |

## `minio` environment

| Variable | Value | Purpose |
|---|---|---|
| `MINIO_ROOT_USER` | `minioadmin` | Root credentials — **console/admin only**; never used by the agent. |
| `MINIO_ROOT_PASSWORD` | `minioadmin_password` | ⚠️ demo value; also hard-coded in the `minio-init` entrypoint. |
| `MINIO_IDENTITY_OPENID_CONFIG_URL` | `http://keycloak:8080/realms/my-realm/.well-known/openid-configuration` | OIDC discovery used to verify STS tokens. |
| `MINIO_IDENTITY_OPENID_CLIENT_ID` | `adk-minio-client` | Client id expected in the JWT `aud`. |
| `MINIO_IDENTITY_OPENID_ROLE_POLICY` | `user-folder-policy` | IAM policy attached to every STS session; also causes MinIO to generate the STS role (logged as `IAM Roles:`). |

## `keycloak` environment & realm

| Item | Value | Where |
|---|---|---|
| `KC_BOOTSTRAP_ADMIN_USERNAME` | `admin` | compose |
| `KC_BOOTSTRAP_ADMIN_PASSWORD` | `admin_password` | compose ⚠️ demo |
| Command | `start-dev --import-realm` | compose (dev mode; imports JSON at boot) |
| Realm | `my-realm` | `my-realm.json` |
| Client | `adk-minio-client` (confidential, secret `uLbimkikuoCbVnSpg0Yzl3MfPJwgnjjD` ⚠️ demo) | `my-realm.json` ↔ `oauth2-proxy.cfg` must match |
| Redirect URIs | `http://localhost:4180/oauth2/callback`, `http://127.0.0.1:4180/oauth2/callback` | `my-realm.json` |
| Audience mapper | adds `adk-minio-client` to `aud` (id + access token) | `my-realm.json` |
| Demo user | `alice` / `password123` | `my-realm.json` |
| `accessTokenLifespan` | `3600` s | `my-realm.json` |
| `ssoSessionIdleTimeout` / `ssoSessionMaxLifespan` | `28800` s | `my-realm.json` |
| `bruteForceProtected` | `true` | `my-realm.json` |
| `sslRequired` | `none` ⚠️ demo | `my-realm.json` |
| Post-logout redirect | `http://localhost:4180/*` | `my-realm.json` (`post.logout.redirect.uris`) |

## `oauth2-proxy.cfg`

| Key | Value | Purpose |
|---|---|---|
| `provider` | `keycloak-oidc` | OIDC provider preset |
| `oidc_issuer_url` | `http://keycloak:8080/realms/my-realm` | Discovery base; must match token `iss` |
| `client_id` / `client_secret` | `adk-minio-client` / ⚠️ demo secret | Confidential client credentials (must match realm) |
| `cookie_secret` | ⚠️ demo 32-byte URL-safe base64 | Encrypts the session cookie |
| `cookie_name` | `_oauth2_proxy` | Session cookie name |
| `cookie_secure` | `false` ⚠️ demo | Set `true` behind HTTPS |
| `cookie_httponly` | `true` | No JS access to the cookie |
| `cookie_samesite` | `lax` | CSRF posture for the OIDC redirect |
| `cookie_refresh` | `2m` | Refresh the upstream access token every 2 minutes (must be < token lifespan) |
| `http_address` | `0.0.0.0:4180` | Listen address |
| `redirect_url` | `http://localhost:4180/oauth2/callback` | Must be in Keycloak `redirectUris` |
| `upstreams` | `http://react-web:80/` | Default upstream (the SPA + nginx) |
| `pass_access_token` | `true` | Injects `X-Forwarded-Access-Token` — **required** by `AuthInjectMiddleware` |
| `pass_user_headers` | `true` | Injects `X-Forwarded-Preferred-Username` / `X-Forwarded-User` |
| `set_xauthrequest` | `true` | Sets `X-Auth-Request-*` headers |
| `email_domains` | `["*"]` | Accept any email domain |
| `whitelist_domains` | `localhost:8080`, `127.0.0.1:8080` | Allow Keycloak host in redirect targets (sign-out chain) |

## `user-folder-policy.json`

Attached to every STS session via `MINIO_IDENTITY_OPENID_ROLE_POLICY`. Three statements:

| # | Actions | Resource | Condition |
|---|---|---|---|
| 1 | `s3:GetBucketLocation` | `arn:aws:s3:::user-files` | — (required by the `minio` SDK's automatic preflight) |
| 2 | `s3:ListBucket` | `arn:aws:s3:::user-files` | `s3:prefix` like `${jwt:preferred_username}/*` |
| 3 | `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject` | `arn:aws:s3:::user-files/${jwt:preferred_username}/*` | — |

`${jwt:preferred_username}` is substituted by MinIO from the verified JWT at STS time. Full analysis: [Security model](security-model.md#iam-policy).

## `react-web/nginx.conf`

| Directive | Value | Why |
|---|---|---|
| ADK location | `location ~ ^/(apps\|run\|run_sse)(/\|$)` | Only session/run endpoints are proxied; everything else is static |
| `resolver` | `127.0.0.11 valid=10s ipv6=off` | Docker DNS re-resolution — prevents stale-IP `502` after container recreation |
| `proxy_pass` | `set $adk_upstream http://adk-server:8000` (variable form) | Forces per-request re-resolution through the `resolver` |
| `proxy_set_header Host` | `$http_host` | Keeps the **port**; ADK's origin gate compares `Origin` vs `Host` |
| Identity headers | forwards `X-Forwarded-Access-Token`, `X-Forwarded-Preferred-Username`, `X-Forwarded-User` | Passes proxy-injected identity to the middleware |
| `proxy_buffering` / `proxy_cache` | `off` | SSE must stream, not buffer |
| `proxy_read_timeout` | `300s` | Long tool executions / model turns |
| `chunked_transfer_encoding` | `on` | Streaming responses |
| SPA fallback | `try_files $uri $uri/ /index.html` | Client-side routing |

## Ports summary

| Port | Service | Published | Audience |
|---|---|---|---|
| `4180` | oauth2-proxy | ✅ | End users (the app) |
| `8080` | keycloak | ✅ ⚠️ restrict | Login + admin console (dev) |
| `9000` | minio (S3/STS) | ✅ ⚠️ restrict | Presigned transfers + dev tooling |
| `9001` | minio (console) | ✅ ⚠️ restrict | Admin (dev) |
| `8000` | adk-server | ❌ `expose` only | Internal — never publish |
| `80` | react-web | ❌ `expose` only | Internal (behind proxy) |
