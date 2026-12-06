# Explanation: Identity & tokens

*Who asserts what at each hop, how long each credential lives, and where the chain of trust actually holds.*

---

## The chain, hop by hop

```text
[1] User           asserts: password to Keycloak
[2] Keycloak       asserts: this session is alice  →  signed JWT (preferred_username, aud, iss, exp)
[3] OAuth2 Proxy   asserts: this cookie ↔ that JWT →  headers X-Forwarded-Access-Token / -Preferred-Username
[4] Middleware     asserts: headers + re-pinned user_id/state  →  ADK request + session state
[5] Agent tools    read:   tool_context.state only
[6] MinIO STS      re-verifies the JWT against Keycloak JWKS →  15-min creds bound to ${jwt:preferred_username}
[7] MinIO S3       enforces: policy resource user-files/{user}/*
```

Each hop's claim, and what backs it:

| Hop | Claim | Backed by | Verifiable by a third party? |
|---|---|---|---|
| 1→2 | "I am alice" | Password (or future MFA) | Keycloak's audit log |
| 2→3 | "this token is alice" | Signature (OIDC discovery + JWKS) | Yes — decode the JWT, check `iss`/`aud`/`exp` |
| 3→4 | "the session presented this token" | Shared secret proxy↔Keycloak; proxy's cookie encryption | **No** — the middleware *trusts* the header (perimeter trust) unless `REQUIRE_JWT_SIGNATURE=true` |
| 4→5 | "the state carries alice's token" | ADK session state; model cannot write it | Readable in the rewritten body (see below) |
| 5→6 | "mint creds for this token" | MinIO independently re-verifies with Keycloak | Yes — MinIO rejects anything Keycloak wouldn't vouch for |
| 6→7 | "these creds may touch alice/*" | IAM policy evaluation inside MinIO | Yes — the policy document is in the repo |

The important asymmetry: **hop 3→4 is the only trust-on-first-use link in default configuration.** Hops 2→3 and 5→6 are cryptographic; hop 6→7 is policy evaluation. Turning on `REQUIRE_JWT_SIGNATURE=true` makes hop 3→4 cryptographic too — that's the single highest-value production hardening step ([Harden for production](../how-to/harden-for-production.md#4-token-validation)).

## What the middleware actually does with identity

In order ([HTTP contract](../reference/http-api.md#path--identity-rewriting-rules)):

1. **Presence check** — no `X-Forwarded-Access-Token` → `401`. This is what makes "bypass the proxy" attempts fail: the header can only come from the proxy, because adk-server isn't published.
2. **Optional cryptographic check** — `REQUIRE_JWT_SIGNATURE=true` → JWKS signature + `aud` + `iss` validation; failure → `401 Invalid Access Token`.
3. **Username resolution** — prefer `X-Forwarded-Preferred-Username`, then `X-Forwarded-User`, else decode the JWT's `preferred_username`/`sub` **without verifying the signature** (the token's authenticity is presumed from the header at this point).
4. **Re-pin the path** — `/apps/{app}/users/{user}/...` gets its `{user}` segment rewritten to the authenticated username (this is why the client's `proxy-user` placeholder is safe).
5. **Re-pin the body + inject state** — for `POST /run` and `/run_sse`: `user_id` is overwritten, and `state_delta.keycloak_token` / `state_delta.username` are set. The rewritten body is what the ADK route — and therefore the session, the model's tools, and the STS exchange — sees.

A client can send *anything*; after step 5, identity is the proxy's assertion, full stop.

## Why the model can't influence identity

The token and username reach tools via ADK's **session state** (`state_delta` merged server-side). Tool call arguments come from the model's JSON output — a different channel. The model could hallucinate `username: "alice"` as a tool argument, but no tool reads identity from arguments; they read `tool_context.state`, which the model has no write path to. This is the same reason [design decision 6](design-decisions.md#6-identity-carried-in-state_delta-not-tool-parameters) exists.

## Token types & lifetimes

| Credential | Issued by | Lifetime | Refresh | Carries identity? |
|---|---|---|---|---|
| **Keycloak access token (JWT)** | Keycloak | `accessTokenLifespan` = 3600 s | Proxy refreshes every `cookie_refresh` = **2 min** | ✅ `preferred_username`, `sub`, `aud`, `iss` |
| **OAuth2 Proxy session cookie** (`_oauth2_proxy`) | oauth2-proxy | Browser session; SSO idle/max = 8 h | n/a (it *is* the session) | ❌ encrypted blob referencing the token |
| **MinIO STS credentials** | MinIO STS | **900 s**, minted per tool call | Re-minted on the next call with the current token | Bound to the JWT's `preferred_username` at mint time |
| **Presigned URL** | `public_client` | **10 min** | None — single-use-by-expiry | Encoded into the signature; bearer capability |
| **ADK session** | adk-server | Container lifetime | n/a | Keyed by re-pinned `{user_id}` |

### The refresh choreography

```text
t=0:00   user logs in          → cookie issued, token T0 (exp 1:00)
t=0:02   proxy refreshes       → T1 silently replaces T0 in the session
t=0:37   user sends a message → request carries T37; middleware injects it; STS mints 15-min creds
t=1:00   T0 would have expired — irrelevant; nobody is using it anymore
t=8:00   SSO idle timeout      → next request redirects to Keycloak login
```

Consequences worth internalizing:

- **A tool call always sees a token younger than 2 minutes** — STS (`DurationSeconds=900`) and token expiry never race in practice.
- **STS creds outlive the request but not the policy** — a leaked presigned URL works for ≤10 min; leaked STS keys for ≤15 min; neither grants a prefix the JWT didn't have.
- **`preferred_username` must exist in the token** — if Keycloak stops issuing it (scope/mapper change), MinIO's `${jwt:preferred_username}` resolves wrong and *every* S3 call fails `AccessDenied`. It's the linchpin claim; see [Configure Keycloak](../how-to/configure-keycloak.md#client-settings-that-must-stay-correct).

## Audience & issuer: three places that must agree

| Consumer | Setting | Expects |
|---|---|---|
| `adk-server` (only if `REQUIRE_JWT_SIGNATURE=true`) | `KEYCLOAK_AUDIENCE` / `KEYCLOAK_ISSUER` | `aud` contains the audience; `iss` equals issuer exactly |
| MinIO STS | `MINIO_IDENTITY_OPENID_CONFIG_URL` + `MINIO_IDENTITY_OPENID_CLIENT_ID` | Discovery doc reachable; client id in `aud` |
| OAuth2 Proxy | `oidc_issuer_url` | Discovery doc; issuer match |

The realm's audience mapper adds `adk-minio-client` to `aud`; compose sets `KEYCLOAK_AUDIENCE=account` (a value Keycloak also includes by default for its `account` client scope). Both work **today** because strict validation is off — flip the flag and you must pick one and align everything ([Configure Keycloak](../how-to/configure-keycloak.md#audience--issuer-for-strict-jwt-validation)).

Hostname subtlety: the *same* realm is reached as `keycloak:8080` from inside the Docker network and `localhost:8080` from the host. The token's `iss` reflects how Keycloak was configured to see itself; if you change ingress (TLS, a public domain), re-check `iss` against every consumer above.

## Session lifecycles (they're different sessions)

Four independent "sessions" are easy to conflate:

| Session | Key | Lives | Ends when |
|---|---|---|---|
| Keycloak SSO session | browser ↔ Keycloak | server-side, 8 h idle/max | logout, timeout, or realm change |
| OAuth2 Proxy session | `_oauth2_proxy` cookie | browser ↔ proxy | `/oauth2/sign_out`, cookie expiry, `cookie_secret` rotation |
| ADK chat session | `{user_id}/{session_id}` | adk-server memory | container restart |
| React conversation | `sessionStorage.adk_session_id` | per browser tab | tab close |

The sign-out button unwinds them in order: clear the tab's ADK id → `/oauth2/sign_out?rd=…` (drops the proxy cookie) → Keycloak end-session endpoint (drops SSO) → redirect back. A partial unwind (e.g. only Keycloak logout) leaves the proxy cookie valid — which is why the chain exists rather than a single redirect.

## Failure signatures by layer

| You see | Layer that rejected | Detail |
|---|---|---|
| Redirect loop / `invalid_redirect_uri` | Keycloak ↔ proxy | [Troubleshoot](../how-to/troubleshoot.md#redirect-loop-or-invalid_redirect_uri-at-login) |
| `401 Missing X-Forwarded-Access-Token` | Middleware (presence) | Proxy not in path, or `pass_access_token` off |
| `401 Invalid Access Token: …` | Middleware (JWKS) | `REQUIRE_JWT_SIGNATURE=true` and aud/iss/signature mismatch |
| `401 Missing username in OAuth2 Proxy headers or token claims` | Middleware (resolution) | No `preferred_username` anywhere in the token |
| `403` on `/run*` | ADK origin gate | `Origin` vs `Host`/`ALLOWED_ORIGINS` |
| `404` on a session call | ADK | Session id belongs to another (re-pinned) user |
| `AccessDenied` from a tool | MinIO policy | Wrong prefix, missing claim, or policy not attached |
| `RoleARN … not defined` / bad partition | STS exchange | `MINIO_ROLE_ARN` ≠ MinIO's generated role |

Each signature tells you **which hop** said no — use it to walk back up this page rather than guessing.

## Further reading

- Controls catalogued against threats: [Security model](../reference/security-model.md).
- Why per-call STS: [Zero-trust isolation](zero-trust-isolation.md#why-per-call-sts-instead-of-cached-credentials).
- The `proxy-user` decision: [Design decisions](design-decisions.md#5-the-proxy-user-placeholder).
