# How to harden for production

The repository ships with **demo defaults**: plain HTTP, committed secrets, lax cookie settings, and admin ports published to the host. Work through this checklist before exposing the stack beyond `localhost`.

Each item lists what to change and where. Configuration values are catalogued in [Configuration](../reference/configuration.md); the reasoning is in [Security model](../reference/security-model.md).

---

## 1. Secrets

- [ ] **`.env`** — set a real `GOOGLE_GENAI_API_KEY`; keep `.env` out of Git (it is already gitignored — verify with `git status`).
- [ ] **OAuth2 Proxy `client_secret`** — replace the value committed in `oauth2-proxy.cfg` **and** `keycloak/my-realm.json` (they must match). Rotate in Keycloak, update both files, `docker compose up -d --force-recreate keycloak oauth2-proxy`.
- [ ] **`cookie_secret`** — generate a fresh 32-byte URL-safe base64 value ([Configure Keycloak](configure-keycloak.md#rotate-the-cookie-secret)).
- [ ] **Keycloak admin password** — `KC_BOOTSTRAP_ADMIN_PASSWORD` in `docker-compose.yaml` (currently `admin_password`).
- [ ] **MinIO root credentials** — `MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD` (currently `minioadmin` / `minioadmin_password`). Update **three places**: compose `minio` service, the `minio-init` entrypoint (`mc alias set ...`), and any docs/scripts.
- [ ] **Demo user `alice`/`password123`** — delete it or change the password in `my-realm.json` (`temporary: true` forces a reset at first login).
- [ ] **`MINIO_ROLE_ARN`** — re-read from `docker compose logs minio | grep "IAM Roles"` after any MinIO/policy change; it must match exactly.

## 2. Transport

- [ ] **Terminate TLS** in front of OAuth2 Proxy (reverse proxy or load balancer on 443).
- [ ] **`cookie_secure = true`** in `oauth2-proxy.cfg` so the session cookie only travels over HTTPS (it is `false` for local HTTP).
- [ ] **`MINIO_USE_SSL = "true"`** if MinIO serves TLS; also point `MINIO_ENDPOINT` / `MINIO_PUBLIC_ENDPOINT` at the TLS hostname.
- [ ] **Keycloak SSL** — the realm sets `"sslRequired": "none"`; raise it to `external`/`all` once HTTPS is in place, and align `oidc_issuer_url`, `KEYCLOAK_ISSUER`, and `MINIO_IDENTITY_OPENID_CONFIG_URL` with the public issuer URL.
- [ ] **Presigned URLs** are signed for `MINIO_PUBLIC_ENDPOINT` — set it to the browser-reachable, TLS-enabled MinIO address.

## 3. Network exposure

- [ ] **Do not publish `adk-server:8000`.** It is `expose:`-only in compose — keep it that way. Publishing it would let callers spoof `X-Forwarded-*` headers directly at the middleware.
- [ ] **Restrict Keycloak `8080` and MinIO API `9000`.** They are currently `ports:`-mapped for local debugging. Behind a reverse proxy, remove the host mappings (keep them `expose:`-only) or firewall them to the proxy's network.
- [ ] **MinIO console `9001`** — admin-only access; never expose publicly.
- [ ] Only **`4180`** (the proxy) should be reachable by end users. Consider putting all services on an internal Docker network with the proxy as the sole ingress.

## 4. Token validation

- [ ] **`REQUIRE_JWT_SIGNATURE = "true"`** in the `adk-server` environment. Default is `false`, which means the middleware trusts any well-formed JWT-shaped string in the header (the real defense then rests on the proxy being the only path in — see [Security model](../reference/security-model.md#residual-risks)).
- [ ] **`KEYCLOAK_JWKS_URL`** points at the JWKS endpoint reachable **from the adk-server container** (currently `http://keycloak:8080/realms/my-realm/protocol/openid-connect/certs`).
- [ ] **`KEYCLOAK_AUDIENCE`** matches an actual `aud` value in your tokens (realm mapper adds `adk-minio-client`; compose sets `account` — pick one and align).
- [ ] **`KEYCLOAK_ISSUER`** matches the token `iss` exactly, e.g. `http://localhost:8080/realms/my-realm` — or the public issuer once TLS/hostname changes are made.
- [ ] Re-test after enabling: sign in, run a chat turn, and confirm no `Invalid Access Token` 401s in `docker compose logs adk-server`.

## 5. Origin & CORS gates

- [ ] **`ALLOWED_ORIGINS`** (adk-server) — remove the Vite dev origins (`:5173`) if unused; list only the real public origin(s).
- [ ] **Keycloak `webOrigins` / `redirectUris`** — replace `localhost` entries with your public domain.
- [ ] **nginx `proxy_set_header Host $http_host;`** — keep the port-preserving host header; ADK's origin gate 403s otherwise ([Troubleshoot](troubleshoot.md#403-from-run-or-run_sse)).
- [ ] **Bucket CORS** — configure `mc cors set user-files ...` to allow only your public origin for presigned transfers.

## 6. Session & token lifetimes

| Knob | Demo value | Consider |
|---|---|---|
| Keycloak `accessTokenLifespan` | `3600` | Shorter (e.g. `900`) for tighter blast radius; the proxy refreshes every 2 m so users won't notice |
| `ssoSessionIdleTimeout` / `MaxLifespan` | `28800` (8 h) | Align with your org's session policy |
| `cookie_refresh` | `2m` | Keep; must be < access-token lifespan |
| STS `DurationSeconds` | `900` (15 m) | Shorter windows = less replay risk, more STS calls |
| Presigned URL expiry | 10 min | Lower for sensitive content |

## 7. Application-level

- [ ] **Plain-text agent instruction** — keep it; it prevents the model from leaking structured internals into markdown, but it is *not* a security control. Isolation comes from STS + path sandbox.
- [ ] **`_safe_user_path` on every new tool** — required; see [Add an agent tool](add-an-agent-tool.md).
- [ ] **Error messages** — tools currently return raw exception strings (`str(e)`), which can leak internal hostnames/ARNs to users. Consider mapping known errors to friendly text before exposing to untrusted users.
- [ ] **Logging & monitoring** — ship `docker compose logs` to a log store; alert on `401`/`AccessDenied` bursts (probing) and on `AssumeRoleWithWebIdentity` failures (config drift).
- [ ] **Rate limiting** — add it at the TLS-terminating proxy; nothing in the stack rate-limits login or chat turns today (Keycloak's `bruteForceProtected: true` covers password guessing only).

## 8. Backup & recovery

- [ ] **`minio_data` volume** — back it up (`docker run --rm -v adk-minio-keycloak_minio_data:/data -v $PWD:/backup alpine tar czf /backup/minio.tgz -C /data .`). Volume name may vary with the project directory — check `docker volume ls`.
- [ ] **`keycloak/my-realm.json`** — it is the source of truth for the realm; commit changes (without real secrets) so the realm can be rebuilt.
- [ ] **`docker-compose.yaml` / configs** — version-control every file referenced by mounts.

## Quick pre-flight verification

After applying changes, re-run the end-to-end checks from the tutorials:

```bash
docker compose up --build -d
docker compose ps
```

1. [First run](../tutorials/01-first-run.md) — sign in, create/read/delete a file, presigned link works.
2. [Prove user isolation](../tutorials/02-prove-user-isolation.md) — second user denied.
3. [Troubleshoot](troubleshoot.md) — intentionally hit one auth failure and confirm it returns `401`/`403`, not `500`.
