# Reference: Security model

How this system enforces multi-tenant file isolation: the four boundaries, the IAM policy, the threat → control matrix, credential lifetimes, and the risks that remain.

---

## The problem: the confused deputy

An LLM agent granted privileged storage credentials is a classic **confused deputy**: prompt injection (`list files in alice/`), path tampering (`../../alice/secret.txt`), or an ordinary application bug can make it act against data the *human caller* was never authorized for. If the only defense is application code or prompt instructions, then the defense fails exactly when the application code or the model fails.

This stack answers by making cross-user access **cryptographically impossible with the credentials the agent holds** — MinIO enforces the prefix, independent of all application code.

## The four boundaries

```text
  Browser ──▶ [1] OAuth2 Proxy ──▶ [2] AuthInjectMiddleware ──▶ [3] _safe_user_path ──▶ [4] MinIO STS + IAM
                  session              identity re-pin             path sandbox           cryptographic
                  cookie               + state injection                                enforcement
```

| # | Boundary | Location | Control | Stops |
|---|---|---|---|---|
| 1 | **Perimeter** | `oauth2-proxy.cfg` + Keycloak | OIDC login, encrypted HTTP-only session cookie, injects `X-Forwarded-Access-Token` / `X-Forwarded-Preferred-Username` | Unauthenticated access; the browser never holds a token |
| 2 | **Application gateway** | `adk-server/main.py` (`AuthInjectMiddleware`) | Requires the token header; optionally validates JWT (signature/aud/iss); **re-pins** the `{user}` path segment and body `user_id` to the authenticated username; injects `keycloak_token` + `username` into `state_delta` | Identity spoofing (`user_id`, session-path impersonation); requests bypassing the proxy (401) |
| 3 | **Path sandbox** | `adk-server/my_agent/agent.py` (`_safe_user_path`) | `posixpath.normpath` + traversal rejection; every key forced under `{username}/` | `../` traversal, absolute paths, prefix-confusion filenames |
| 4 | **Cryptographic storage** | MinIO STS + `user-folder-policy.json` | Per-call `AssumeRoleWithWebIdentity`; policy resource `user-files/${jwt:preferred_username}/*` evaluated **by MinIO** | *Everything else* — a fully compromised model, middleware bug, or tool bug still gets `AccessDenied` |

Any single boundary is sufficient to stop cross-tenant access; all four must fail simultaneously for a breach.

## IAM policy

`user-folder-policy.json`, attached to every STS session through `MINIO_IDENTITY_OPENID_ROLE_POLICY` (MinIO substitutes `${jwt:*}` variables from the **verified** JWT):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetBucketLocation"],
      "Resource": "arn:aws:s3:::user-files"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": "arn:aws:s3:::user-files",
      "Condition": {
        "StringLike": { "s3:prefix": ["${jwt:preferred_username}/*"] }
      }
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::user-files/${jwt:preferred_username}/*"
    }
  ]
}
```

| Statement | Why it exists |
|---|---|
| `GetBucketLocation` | The `minio` Python SDK performs this region-lookup preflight before *every* operation; without it all SDK calls fail `AccessDenied` even with correct object permissions |
| `ListBucket` (prefix-conditioned) | Listing is a bucket-level action; the `s3:prefix` condition limits results to the caller's folder |
| Object actions on `user-files/{user}/*` | Read/write/delete confined to the caller's prefix |

**Consequences of the design:**

- The policy has **no allow statement for other prefixes** — denial is the default.
- `${jwt:preferred_username}` resolves from the token MinIO verified against Keycloak; the application cannot influence it.
- There is no `DeleteBucket`, no policy administration, no cross-prefix `GetObject` — root-equivalent capability never leaves MinIO's admin credentials, which the agent never receives.

## Threat → control matrix

| Threat | Primary control | Secondary control | Evidence / test |
|---|---|---|---|
| Unauthenticated request to the backend | [1] Proxy session cookie; middleware 401 without `X-Forwarded-Access-Token` | nginx only exposes the proxy | Send a request without the header → 401 |
| Spoofed `user_id` in `/run` body | [2] Middleware overwrites `user_id` | [4] STS binds to token's claim, not body | Send `"user_id": "alice"` as bob → runs as bob |
| Spoofed session path `/apps/.../users/alice/...` | [2] `_USER_SCOPED_PATH` rewrites segment | ADK 404 on foreign session | Cross-user session reuse → 404 |
| Direct access to `adk-server:8000` | Not published; `expose` only | [2] 401 without proxy headers | [Harden for production](../how-to/harden-for-production.md#3-network-exposure) |
| Path traversal `../../alice/x` | [3] `_safe_user_path` rejects | [4] resolved key still under wrong prefix → denied | `Invalid file path` error string |
| Prompt injection: "read alice's file" | [4] STS policy denies `alice/*` | [3] path pinned to caller's prefix; instruction says never try | [Prove user isolation](../tutorials/02-prove-user-isolation.md) |
| Stolen/leaked access token replayed | [4] MinIO STS verifies signature + expiry | [2] optional `REQUIRE_JWT_SIGNATURE` | Expiry: 1 h token / 15 m STS window |
| Token with wrong audience/issuer | [4] MinIO OIDC validation | [2] `KEYCLOAK_AUDIENCE` / `KEYCLOAK_ISSUER` when `REQUIRE_JWT_SIGNATURE=true` | 401 `Invalid Access Token` |
| Model bug listing the bucket root | [4] `ListBucket` prefix condition | [3] `prefix = f"{username}/"` | Empty/foreign listing impossible |
| Browser fetches another user's object | [4] Presigned URL only exists for caller's key, signed with caller's STS creds | URL expires in 10 min | Guessing URLs yields `AccessDenied` |
| Root MinIO credentials abused | Never given to agent/proxy/browser | Compose-internal only; console is the exposure point | [Harden for production](../how-to/harden-for-production.md#1-secrets) |

## Identity flow (who asserts what)

```text
Keycloak      → issues JWT with preferred_username (verified signature, issuer)
OAuth2 Proxy  → validates JWT via OIDC, asserts headers X-Forwarded-Access-Token / -Preferred-Username
Middleware    → trusts *only* those headers; re-pins path segment + user_id; injects state
Agent tools   → trust only tool_context.state (never request data)
MinIO STS     → independently re-verifies the JWT against Keycloak JWKS; substitutes ${jwt:preferred_username}
```

No hop trusts the previous hop's *assertion about identity* without either a shared secret (proxy↔middleware trust is perimeter-internal) or cryptographic verification (MinIO↔Keycloak). Details: [Identity & tokens](../explanation/identity-and-tokens.md).

## Credential lifetimes

| Credential | Lifetime | Issued by | Scope |
|---|---|---|---|
| Keycloak access token | `accessTokenLifespan` = **3600 s** | Keycloak | API access; contains `preferred_username` |
| OAuth2 Proxy session cookie | browser session; refreshed every **2 min** (`cookie_refresh`); SSO idle/max **8 h** | oauth2-proxy | Gateway session |
| MinIO STS credentials | **900 s** (15 min), minted **per tool call** | MinIO STS | `user-files/{user}/*` only |
| Presigned URL | **10 min** | `public_client` with STS creds | Single object, single method (GET or PUT) |
| ADK session | in-memory (container lifetime) | adk-server | Chat history for one `{user}`/`session_id` |

Short-lived, per-call STS credentials mean a leaked object key or URL has a small blast radius, and stolen STS credentials die in ≤15 minutes even if the underlying token is still valid.

## Residual risks

Honest limits of the current configuration — all addressed in [Harden for production](../how-to/harden-for-production.md):

| Risk | Current state | Why it's accepted here | Production fix |
|---|---|---|---|
| Middleware trusts proxy headers without verifying the JWT | `REQUIRE_JWT_SIGNATURE=false` | Dev convenience; safety relies on `adk-server` not being reachable except through the proxy | `REQUIRE_JWT_SIGNATURE=true` + correct `KEYCLOAK_*` |
| Username fallback decodes JWT **unverified** | `_extract_username` when headers absent | Only reachable if proxy headers are stripped | Same as above; headers are normally present anyway |
| Committed demo secrets | client secret, cookie secret, MinIO root, `alice` password in repo | Local demo only | Rotate everywhere ([Configure Keycloak](../how-to/configure-keycloak.md)) |
| Admin ports published | Keycloak `8080`, MinIO `9000`/`9001` on host | Needed for login + console + presigned URLs from host | Publish only `4180`; front Keycloak/MinIO with the TLS proxy |
| Presigned URL sharing | Any holder of a live URL can fetch the object for 10 min | Inherent to presigned URLs | Shorten expiry; add bucket-level authorization if sharing must be revocable |
| User can delete/overwrite **their own** data | By design | It's their folder | Versioning/retention on the bucket if needed |
| No content scanning of uploaded files | Text files only via agent; presigned PUT allows any bytes | Out of scope | Antivirus/scan pipeline before serving |
| Prompt-level guardrails are advisory | Instruction says "never access outside the folder" | Defense-in-depth layer, not the boundary | Keep — but never rely on it alone |
| Error strings leak internals | `str(e)` returned to the model/user | Debuggability in dev | Map to friendly messages in prod |
| Keycloak has no data volume | Realm re-imported on recreate | Dev ergonomics | External database for Keycloak |

## Verification tests

| Test | Expected | Where |
|---|---|---|
| Missing `X-Forwarded-Access-Token` | `401` | [Troubleshoot](../how-to/troubleshoot.md#401-in-adk-server-missing-x-forwarded-access-token-from-oauth2-proxy) |
| Foreign `Origin` | `403` | [Troubleshoot](../how-to/troubleshoot.md#403-from-run-or-run_sse) |
| Cross-user read/write | `AccessDenied` / `NoSuchKey` | [Prove user isolation](../tutorials/02-prove-user-isolation.md) |
| `../` traversal input | `Invalid file path` | same |
| Another user's session id | `404` | same |
| Correct origin + token | `200`, streamed reply | [First run](../tutorials/01-first-run.md) |

The same matrix was exercised end-to-end as documented in the repository README (*Verified End-to-End*).
