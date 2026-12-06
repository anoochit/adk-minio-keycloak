# How to troubleshoot

Symptom-first fixes, grouped by layer. Each entry gives the likely cause and the fix; cross-references point to the reference/explanation docs for the underlying mechanics.

**First moves for any problem:**

```bash
docker compose ps                          # is everything running?
docker compose logs -f oauth2-proxy adk-server minio keycloak
```

---

## Login & OAuth2 Proxy

### Redirect loop or `invalid_redirect_uri` at login

- **Cause:** the callback URL isn't allowed by the Keycloak client, or `oidc_issuer_url` doesn't match the realm.
- **Fix:** in `my-realm.json` ensure `http://localhost:4180/oauth2/callback` is in `redirectUris`; ensure `oidc_issuer_url` in `oauth2-proxy.cfg` is exactly `http://keycloak:8080/realms/my-realm`. Recreate: `docker compose up -d --force-recreate keycloak oauth2-proxy`. See [Configure Keycloak](configure-keycloak.md).

### `401` in adk-server: "Missing X-Forwarded-Access-Token from OAuth2 Proxy"

- **Cause:** either the request bypassed the proxy, or the proxy isn't forwarding the token.
- **Fix:**
  1. Confirm `pass_access_token = true` and `pass_user_headers = true` in `oauth2-proxy.cfg`, then `docker compose restart oauth2-proxy`.
  2. Confirm you're browsing via **`http://localhost:4180`** — not `:8080` (Keycloak), not `:5173` (Vite), not `adk-server:8000` directly.
  3. Check the token is a JWT, not opaque: [Identity & tokens](../explanation/identity-and-tokens.md).

### Proxy fails at startup: `cookie_secret` error

- **Cause:** `cookie_secret` isn't a valid 16/24/32-byte key in URL-safe base64.
- **Fix:** generate one and paste it into `oauth2-proxy.cfg`:

  ```bash
  python3 -c 'import os,base64; print(base64.urlsafe_b64encode(os.urandom(32)).decode())'
  ```

### User signed in but the app still shows 401 / stale identity

- **Cause:** old session cookie minted before a secret or claim change.
- **Fix:** sign out via the button (clears proxy cookie + Keycloak SSO), or clear `_oauth2_proxy` cookie manually and reload.

---

## adk-server auth middleware

### `403` from `/run` or `/run_sse`

- **Cause:** ADK's origin gate compares the request `Origin` against the `Host` it receives; a mismatch (typically nginx stripping the port) fails.
- **Fix:**
  1. The proxy origin must be listed in `ALLOWED_ORIGINS` for `adk-server` (default includes `http://localhost:4180`).
  2. nginx must forward the host **with port**: `proxy_set_header Host $http_host;` (`$host` strips the port — don't use it). Already set in `react-web/nginx.conf`; don't regress it.

### Auth failures return `500` instead of `401`

- **Cause:** `HTTPException` raised inside middleware bypasses Starlette's exception handlers.
- **Fix:** return `JSONResponse(status_code=401)` instead — this is what `_unauthorized()` in `main.py` does. If you add new auth checks, reuse `_unauthorized()`.

### `RuntimeError: Unexpected message received: http.request`, or identity rewrite silently ignored

- **Cause:** body rewriting from `BaseHTTPMiddleware` — Starlette caches `request.body()` and forwards the cached bytes, so the route never sees your patched body, and the disconnect handshake breaks.
- **Fix:** keep body rewriting in raw ASGI middleware with a replay `receive` (`AuthInjectMiddleware` / `_single_body_receive`). Don't migrate it to `BaseHTTPMiddleware`.

### `/run_sse` connects but no reply text ever arrives

- **Cause:** the replayed body channel returned `http.disconnect` too eagerly, cancelling the `StreamingResponse` before the model finished.
- **Fix:** the replay must yield the real channel after the first message (`_single_body_receive` already does this). Verify the request isn't timing out: `docker compose logs adk-server`.

### A caller can act as another user (identity not re-pinned)

- **Cause:** a new endpoint writes user identity outside the rewritten path/body sets.
- **Fix:** `AuthInjectMiddleware` re-pins the user segment of `/apps/{app}/users/{user}/...` (regex `_USER_SCOPED_PATH`) and the `user_id` of POST bodies to `/run` and `/run_sse` (`REWRITTEN_PATHS`). Any new identity-bearing endpoint must be added to those rules — and re-tested per [Prove user isolation](../tutorials/02-prove-user-isolation.md).

---

## Nginx & SSE streaming

### `502 Bad Gateway` after recreating `adk-server`

- **Cause:** nginx resolved the upstream IP once at startup and keeps the dead address.
- **Fix:** the config already uses `resolver 127.0.0.11 valid=10s ipv6=off;` + `set $adk_upstream http://adk-server:8000; proxy_pass $adk_upstream;` so the IP is re-resolved every 10s. If you edited `nginx.conf`, keep that pattern; then `docker compose up --build -d react-web`.

### Reply text appears twice in the chat ("Hello! Hello!")

- **Cause:** ADK sends `partial=true` deltas **and** a final `partial=false` event repeating the full text; appending both duplicates the reply.
- **Fix:** append deltas (`onToken`), and let the final event **replace** the text (`onFinal`) — see `adkStream.ts` and [SSE streaming](../explanation/streaming.md). If you wrote a custom consumer, follow the same rule.

### Streaming stalls or buffers until the end

- **Cause:** nginx buffering re-enabled, or read timeout too short for long tool calls.
- **Fix:** the ADK location must keep `proxy_buffering off; proxy_cache off; proxy_read_timeout 300s; chunked_transfer_encoding on;` (in `react-web/nginx.conf`). Rebuild `react-web` after changes.

### `409 Conflict` when creating a session

- **Not a bug:** the session already exists — that satisfies "ensure". The client treats 409 as success (`ensureAdkSession` in `adkStream.ts`). Only a **non-409** failure throws.

---

## Gemini / model

### `No API key was provided` from Gemini

- **Cause:** this ADK build reads `GOOGLE_API_KEY`/`GEMINI_API_KEY`, not `GOOGLE_GENAI_API_KEY`.
- **Fix:** `main.py` bridges it automatically when neither is set — verify `.env` defines `GOOGLE_GENAI_API_KEY` **and** that compose passes it (`env_file: .env` + `environment`). Then `docker compose up -d adk-server`. Check `docker compose logs adk-server` for the bridge comment path.

---

## MinIO STS & S3

### `AccessDenied` calling `AssumeRoleWithWebIdentity`

- **Fix checklist:**
  1. `MINIO_IDENTITY_OPENID_CONFIG_URL` reachable **from the minio container**: `http://keycloak:8080/realms/my-realm/.well-known/openid-configuration`.
  2. `MINIO_IDENTITY_OPENID_CLIENT_ID` matches the realm client (`adk-minio-client`).
  3. The JWT isn't expired (1 h `accessTokenLifespan`; the proxy refreshes every 2 m).
  4. `docker compose logs keycloak` for OIDC fetch errors.

### `RoleARN parse err: invalid ARN - bad partition field` or `RoleARN ... is not defined`

- **Cause:** `MINIO_ROLE_ARN` doesn't match the role MinIO generated from `MINIO_IDENTITY_OPENID_ROLE_POLICY`. MinIO uses partition **`minio`**, not `aws`.
- **Fix:** read the real ARN and put it in the `adk-server` environment:

  ```bash
  docker compose logs minio | grep "IAM Roles"
  # INFO: IAM Roles: arn:minio:iam:::role/<generated>
  ```

  The value is stable across restarts. Update `MINIO_ROLE_ARN` in `docker-compose.yaml`, then `docker compose up -d adk-server`.

### Every S3 call fails with `AccessDenied`, but raw `boto3` with admin keys works

- **Cause:** the `minio` Python SDK performs an automatic `s3:GetBucketLocation` preflight before each operation; the policy didn't grant it.
- **Fix:** `user-folder-policy.json` must include `s3:GetBucketLocation` on `arn:aws:s3:::user-files` (it does). If you edited the policy, re-apply it:

  ```bash
  mc admin policy create local user-folder-policy user-folder-policy.json
  # or simply re-run the init job:
  docker compose up minio-init
  ```

### `AccessDenied` on `ListBucket` / `GetObject` / `PutObject` inside your own `{username}/`

- **Fix checklist:**
  1. The token actually contains `preferred_username` matching the prefix you expect (decode the JWT; see [Configure Keycloak](configure-keycloak.md)).
  2. `user-folder-policy.json` conditions still use `${jwt:preferred_username}/*` and weren't mangled by a policy edit.
  3. `minio-init` finished cleanly: `docker compose logs minio-init` (bucket `user-files` + policy `user-folder-policy` exist — check in the console at `:9001`).

### Presigned URL fails in the browser (upload/download link error)

- **Cause:** the URL was signed for an internal Docker hostname, or bucket CORS blocks the browser origin.
- **Fix:**
  1. URLs must be minted with the **public** endpoint: `MINIO_PUBLIC_ENDPOINT=localhost:9000` (the `public_client` in `agent.py`). `minio` must be published on the host (`9000:9000` — it is).
  2. Set CORS on the bucket for your app origin:

     ```bash
     mc cors set user-files /path/to/cors.json   # or use the MinIO console
     ```

### `Invalid file path` or `Invalid username` from a tool

- **Cause:** `_safe_user_path` rejected the input — `../` traversal, empty name, or `.`/`..`.
- **Fix:** expected behavior (boundary 2 of the [Security model](../reference/security-model.md)). Rephrase the request with a plain filename relative to your folder.

---

## Frontend

### Page won't load / assets 404 behind the proxy

- **Fix:** the proxy upstream is `http://react-web:80/` (`oauth2-proxy.cfg`); confirm `react-web` is up (`docker compose ps`) and that you're on `:4180`.

### Sign-out doesn't fully log out

- **Flow:** the button hits `/oauth2/sign_out?rd=<keycloak-logout-url>` — proxy cookie first, then Keycloak end-session. If it stops early, verify `post.logout.redirect.uris` in `my-realm.json` allows `http://localhost:4180/*` (it does by default).

### Stale conversation after switching users

- **Cause:** ADK session id lives in `sessionStorage` (`adk_session_id`) — shared across users **in the same tab**.
- **Fix:** use a private window per user, or close the tab (sessionStorage is per-tab and cleared on close). The middleware re-pins identity regardless, so a stale id cannot cross users — it may only 404.

---

## Still stuck?

1. Capture: `docker compose ps`, the failing request's status/body (DevTools → Network), and `docker compose logs --since 10m <service>`.
2. Check the threat → control matrix in [Security model](../reference/security-model.md) to identify which layer reported the error — the layer that rejects tells you where to look.
3. For design rationale behind these failure modes, see [Design decisions](../explanation/design-decisions.md) and the nine lessons in [article.md](../article.md).
