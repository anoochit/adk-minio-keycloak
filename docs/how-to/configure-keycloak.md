# How to configure Keycloak

Manage the realm, users, clients, claims, and secrets that back the whole stack.

**Where things live**

| Item | File / location |
|---|---|
| Realm definition (imported at boot) | `keycloak/my-realm.json` |
| Realm import mechanism | `docker-compose.yaml` → `command: start-dev --import-realm` + read-only volume mount |
| OAuth client id/secret used by the proxy | `oauth2-proxy.cfg` (`client_id`, `client_secret`) |
| Proxy callback that must be whitelisted | `http://localhost:4180/oauth2/callback` |

---

## Realm changes are ephemeral unless you edit the JSON

> ⚠️ **This is the most common surprise in this stack.**

Keycloak has **no data volume** in this stack. The admin console writes to the container's writable layer:

- `docker compose restart keycloak` → your changes survive.
- `docker compose down` + `up` → the container is recreated and `my-realm.json` is re-imported; console-made changes are **lost**.

Two ways to make changes permanent:

1. **Edit `keycloak/my-realm.json` directly** (recommended for repeatable setups), then recreate Keycloak: `docker compose up -d --force-recreate keycloak`.
2. **Export from the admin console** after making changes (Master realm → *Export*), and paste the relevant fragments back into `my-realm.json`.

## Create or change users

Add to the `users` array in `my-realm.json`:

```json
{
  "username": "bob",
  "email": "bob@example.com",
  "firstName": "Bob",
  "lastName": "Test",
  "enabled": true,
  "emailVerified": true,
  "credentials": [
    { "type": "password", "value": "change-me", "temporary": false }
  ]
}
```

Or use the admin console (<http://localhost:8080> → `my-realm` → Users) for one-off users, remembering the ephemerality rule above.

The pre-created demo user is **`alice` / `password123`**.

## Client settings that must stay correct

The realm's OIDC client is `adk-minio-client`. If you change it, keep these in sync:

| Setting | Value | Consumed by |
|---|---|---|
| Client ID | `adk-minio-client` | `oauth2-proxy.cfg` → `client_id`; MinIO → `MINIO_IDENTITY_OPENID_CLIENT_ID` |
| Client secret | must equal `client_secret` in `oauth2-proxy.cfg` | OAuth2 Proxy token exchange |
| Valid Redirect URIs | must include `http://localhost:4180/oauth2/callback` | Proxy callback; a mismatch causes `invalid_redirect_uri` / login loops |
| Web Origins | `http://localhost:4180` | CORS during the OIDC flow |
| Audience mapper (`oidc-audience-mapper`) | adds `adk-minio-client` to `aud` | JWT validation when `REQUIRE_JWT_SIGNATURE=true` |
| `preferred_username` claim | provided by the default `profile` scope | MinIO STS policy variable `${jwt:preferred_username}`; middleware header fallback |

To verify `preferred_username` is present, decode an access token (e.g. paste it into jwt.io, or inspect it in the proxy's debug output): the claim must be `alice`, `bob`, … — if it is missing, MinIO's policy resolves to the wrong prefix and every S3 call fails with `AccessDenied`.

## Change the redirect URI or ports

If you publish the proxy on a different host port (e.g. `4181`):

1. `oauth2-proxy.cfg` → `redirect_url = "http://localhost:4181/oauth2/callback"`
2. `my-realm.json` → `redirectUris` and `webOrigins`
3. `docker-compose.yaml` → port mapping
4. `ALLOWED_ORIGINS` in the `adk-server` environment (the proxy origin must be listed or ADK returns 403)

Then `docker compose up -d --force-recreate keycloak oauth2-proxy adk-server`.

## Rotate the client secret

1. Generate a new secret (admin console → Clients → `adk-minio-client` → Credentials → *Regenerate*), **or** pick a new random value in `my-realm.json`.
2. Put the same value in **both** `my-realm.json` (`secret`) and `oauth2-proxy.cfg` (`client_secret`).
3. Recreate both containers:

   ```bash
   docker compose up -d --force-recreate keycloak oauth2-proxy
   ```

4. Sign out and sign back in — old sessions carry the old token and will fail validation.

## Rotate the cookie secret

OAuth2 Proxy's `cookie_secret` encrypts the session cookie. Generate a 32-byte URL-safe base64 value:

```bash
python3 -c 'import os,base64; print(base64.urlsafe_b64encode(os.urandom(32)).decode())'
```

Put it in `oauth2-proxy.cfg` → `cookie_secret`, then `docker compose restart oauth2-proxy`. All existing sessions are invalidated.

> It must be 16, 24, or 32 bytes after decoding — a wrong length fails at startup.

## Token & session lifetimes

Tuned in `my-realm.json`:

| Setting | Default here | Effect |
|---|---|---|
| `accessTokenLifespan` | `3600` (1 h) | Access-token validity; MinIO STS rejects expired tokens |
| `ssoSessionIdleTimeout` | `28800` (8 h) | Keycloak SSO idle timeout |
| `ssoSessionMaxLifespan` | `28800` (8 h) | Absolute SSO lifetime |
| `bruteForceProtected` | `true` | Lockout after repeated bad logins |

The proxy refreshes its token every 2 minutes (`cookie_refresh = "2m"` in `oauth2-proxy.cfg`), so users stay signed in without re-login until the SSO timeout applies.

## Audience & issuer for strict JWT validation

With `REQUIRE_JWT_SIGNATURE=true`, `adk-server` validates `aud` and `iss` using `KEYCLOAK_AUDIENCE` / `KEYCLOAK_ISSUER` (see [Configuration](../reference/configuration.md)):

- `KEYCLOAK_AUDIENCE` must match a value in the token's `aud` claim. The realm's audience mapper adds `adk-minio-client`; the compose file currently sets `account` — align whichever you rely on.
- `KEYCLOAK_ISSUER` must equal the token's `iss`, e.g. `http://localhost:8080/realms/my-realm`.

After changing either, `docker compose up -d adk-server` and watch `docker compose logs adk-server` for `Invalid Access Token` 401s.

## Quick reference: pre-baked realm

| Property | Value |
|---|---|
| Realm | `my-realm` |
| Client | `adk-minio-client` (confidential, secret auth) |
| Redirect URIs | `http://localhost:4180/oauth2/callback`, `http://127.0.0.1:4180/oauth2/callback` |
| Demo user | `alice` / `password123` |
| Admin login | `admin` / `admin_password` |
| Issuer URL | `http://localhost:8080/realms/my-realm` (also used by MinIO via `http://keycloak:8080/...` inside the Docker network) |

See also: [Troubleshoot](troubleshoot.md#login--oauth2-proxy) for login-loop and claim errors, and [Identity & tokens](../explanation/identity-and-tokens.md) for how tokens flow through the system.
