# Explanation: Design decisions

Why the code looks the way it does. Each entry states the problem, the decision, and the trade-off. Implementation details live in the [reference docs](../reference/); the big-picture security rationale is in [Zero-trust file isolation](zero-trust-isolation.md).

---

## 1. Raw ASGI middleware instead of `BaseHTTPMiddleware`

**Problem.** The middleware must rewrite the request body of `/run` and `/run_sse` (to re-pin `user_id` and inject `state_delta`).

**Rejected:** Starlette's `BaseHTTPMiddleware`. It buffers the body when you call `request.body()` and forwards *those cached bytes* downstream — patches to `request._receive` never reach the route, so the rewrite is silently ignored. Worse, it corrupts the disconnect handshake: a streaming response (`/run_sse`) waits on `http.disconnect` concurrently, and the broken handshake surfaces as `RuntimeError: Unexpected message received: http.request` or cancels the stream before the model replies.

**Decision:** `AuthInjectMiddleware` is a raw ASGI class operating on `scope`/`receive`/`send`, and body rewriting goes through `_single_body_receive` — a replay channel that yields the rewritten body **once**, then defers to the real channel (which only ever yields the true disconnect afterwards).

**Trade-off:** raw ASGI is more verbose and easy to get wrong (you own header decoding, path rewriting, response construction). The alternative's silent failures were worse.

## 2. Return `JSONResponse(401)` instead of raising `HTTPException`

**Problem.** Auth failures inside middleware.

**Decision:** `_unauthorized()` *returns* a `JSONResponse(status_code=401)` and the middleware sends it directly.

**Why:** an `HTTPException` raised from inside HTTP middleware bypasses Starlette's exception handlers and surfaces as `500 Internal Server Error` — wrong status, confusing logs, and clients that retry on 5xx.

**Trade-off:** you must remember to `return` rather than `raise` in every new check (documented as a convention in [Troubleshoot](../how-to/troubleshoot.md#auth-failures-return-500-instead-of-401)).

## 3. CORS added *after* auth in the middleware stack

**Problem.** 401 responses from the auth middleware need CORS headers, or the browser reports a CORS error instead of the useful 401.

**Decision:** `app.add_middleware(AuthInjectMiddleware)` first, `CORSMiddleware` second. Starlette's `add_middleware` **prepends**, so the last one added is **outermost** — CORS wraps auth.

```text
request → CORSMiddleware → AuthInjectMiddleware → ADK app
```

**Trade-off:** the ordering looks backwards if you assume "added = innermost"; it's a Starlette quirk worth a comment (present in `main.py`).

## 4. Two MinIO clients (dual DNS visibility)

**Problem.** Inside Docker, MinIO is `minio:9000`; the browser on the host only knows `localhost:9000`. A presigned URL embeds the endpoint it was signed against — sign with `minio:9000` and the browser gets a hostname it can't resolve.

**Decision:** `_get_user_minio_client` returns two clients sharing the same STS credentials:

- `internal_client` (`MINIO_ENDPOINT`, e.g. `minio:9000`) — all backend operations;
- `public_client` (`MINIO_PUBLIC_ENDPOINT`, e.g. `localhost:9000`) — **only** `presigned_get_object` / `presigned_put_object`.

**Trade-off:** two objects to keep in sync — but they're created together from one credential set, so drift isn't possible within a call. The alternative (one client + per-call endpoint override) scatters endpoint logic across every presign call.

## 5. The `proxy-user` placeholder

**Problem.** The React client must construct ADK URLs (`/apps/.../users/{user}/sessions/...`) and bodies (`user_id`) but **must not know the real username** — that would mean shipping identity to the browser, where it can be tampered with.

**Decision:** the client hard-codes `proxy-user` everywhere; `AuthInjectMiddleware` rewrites the path segment (regex `_USER_SCOPED_PATH`) and the body `user_id` to the authenticated username before the ADK route sees the request.

**Consequences:**

- The client needs no auth code, no token, no username — one less thing to leak (`README`: *"No client-side secrets"*).
- The session created under `/users/proxy-user/...` is immediately re-scoped to the real user, so session ownership and tool identity always agree.
- Anyone bypassing the rewrite (calling adk-server directly with a forged path) still hits the 401-without-token check first.

**Trade-off:** debugging is momentarily confusing (logs/bodies show `proxy-user`) — documented in [Prove user isolation](../tutorials/02-prove-user-isolation.md#5-watch-identity-being-re-pinned-optional).

## 6. Identity carried in `state_delta`, not tool parameters

**Problem.** Tools need the caller's JWT and username, but the model shouldn't be able to supply them as arguments (a model that sets `username="alice"` would defeat the whole design).

**Decision:** the middleware injects `state_delta.keycloak_token` and `state_delta.username`; ADK merges `state_delta` into session state; tools read `tool_context.state` — a channel the **model has no write access to**.

**Trade-off:** requires the raw-ASGI body rewrite (decision 1) to exist at all. But the alternative — trusting any model-supplied parameter — would be a boundary the model could cross, i.e. no boundary.

## 7. Bridging `GOOGLE_GENAI_API_KEY` → `GOOGLE_API_KEY`

**Problem.** The compose file and `.env` use `GOOGLE_GENAI_API_KEY`, but this ADK build's Gemini client only reads `GOOGLE_API_KEY` / `GEMINI_API_KEY`. Without a bridge, every model call dies with `No API key was provided`.

**Decision:** at import time, `main.py` copies `GOOGLE_GENAI_API_KEY` into `GOOGLE_API_KEY` **only if neither of the real names is already set** — never clobbering an explicit value.

**Trade-off:** an indirection that can confuse debugging (which variable is actually used?). Mitigated by a comment at the bridge site and a [Troubleshoot entry](../how-to/troubleshoot.md#no-api-key-was-provided-from-gemini). The other options — forking ADK or renaming the env var everywhere — cost more.

## 8. `cookie_refresh = "2m"` on the proxy

**Problem.** The access token forwarded in `X-Forwarded-Access-Token` expires with the Keycloak access token (1 h). A user mid-conversation would suddenly get 401s.

**Decision:** OAuth2 Proxy refreshes the token every 2 minutes in the background; the cookie session itself outlives individual tokens.

**Trade-off:** more OIDC refresh traffic (trivial locally); the STS exchange uses whatever token the *current* request carries, so a tool call always sees a fresh-enough token.

## 9. Per-call STS exchange

**Problem.** Cache STS credentials or not?

**Decision:** every tool call re-runs `assume_role_with_web_identity` (see [Zero-trust isolation](zero-trust-isolation.md#why-per-call-sts-instead-of-cached-credentials)) — freshness and correct token binding over a saved round-trip.

## 10. Plain-text-only agent instruction

**Problem.** Markdown in chat replies renders badly in the simple chat UI and invites the model to dress up data with headers/backticks.

**Decision:** the root agent instruction mandates plain text (no headings, bold, lists, code blocks, links).

**Trade-off:** none security-wise — it is explicitly **not** a security control (the model could still emit markdown). The real guardrails are layers 2–4 of the [Security model](../reference/security-model.md).

## 11. Session id in `sessionStorage`, 409 = success

**Problem.** ADK sessions must exist before `/run_sse`; creating an existing one returns `409 Conflict`.

**Decisions:**

- The client generates the session id once per browser tab (`sessionStorage.adk_session_id`, `crypto.randomUUID()` with a timestamp fallback) — no server round-trip for id allocation, and conversations are naturally per-tab.
- `ensureAdkSession` treats **409 as success** ("the session already exists" is exactly what *ensure* means) and only throws on other non-2xx. Without this, every second message in a tab would error.

**Trade-off:** a stale id from a previous user in the *same tab* can survive a user switch — harmless because the middleware re-pins identity (the stale session 404s rather than leaking), but it can produce a confusing error; the fix is a new tab, per [Troubleshoot](../how-to/troubleshoot.md#stale-conversation-after-switching-users).

## 12. nginx: dynamic upstream, port-preserving `Host`, SSE-off buffering

Three small nginx choices that each fixed a real bug:

| Choice | Failure it prevents |
|---|---|
| `resolver 127.0.0.11 valid=10s` + `set $adk_upstream ...` (variable `proxy_pass`) | nginx caches the upstream IP at startup → `502 Bad Gateway` forever after `adk-server` is recreated with a new IP |
| `proxy_set_header Host $http_host` (not `$host`) | `$host` strips the port → ADK's origin gate compares `Origin: http://localhost:4180` against `Host: http://localhost` → `403` |
| `proxy_buffering off; proxy_cache off; proxy_read_timeout 300s` | Buffered SSE = replies appear only at the end (or time out on long tool calls) |

Details in [SSE streaming](streaming.md).

## 13. Health-gated Compose ordering

**Problem.** MinIO needs Keycloak's OIDC discovery *at boot* to enable STS; the agent needs the bucket and policy to exist; the proxy needs everything upstream.

**Decision:** explicit `depends_on` conditions (`service_healthy` for Keycloak via a TCP healthcheck) plus a `minio-init` one-shot job that polls until `mc` can reach MinIO, then creates the bucket + policy and `exit 0`.

**Trade-off:** startup is slower (~30 s for Keycloak) but deterministic — no manual "wait and restart" step, no race where the agent starts before the policy exists.

## 14. Ephemeral Keycloak (no volume)

**Decision:** Keycloak's data directory is not persisted; `start-dev --import-realm` re-imports `my-realm.json` whenever the container is recreated.

**Why:** for a demo/reference stack, the JSON file *is* the source of truth — reproducible from a clean checkout, no migration story, no stale admin-console state hiding in a volume.

**Trade-off:** admin-console changes vanish on `down`+`up` — called out prominently in [Configure Keycloak](../how-to/configure-keycloak.md#realm-changes-are-ephemeral-unless-you-edit-the-json). Production deployments should give Keycloak a real database ([Harden for production](../how-to/harden-for-production.md)).

## 15. `REQUIRE_JWT_SIGNATURE` defaults to off

**Decision:** the middleware's own JWT validation is opt-in (`false` in compose); the *real* cryptographic check happens in MinIO STS, which always verifies.

**Reasoning:** in the intended topology the proxy is the only path to adk-server, so the header is trustworthy-by-perimeter; enabling strict validation locally caused more `401` debugging (audience/issuer mismatches between `localhost` and `keycloak` hostnames) than risk it mitigated.

**Honest caveat:** this is a **dev convenience**, not a production posture — with the flag off, layer 2 of the security model trusts the perimeter rather than the token. Production must set `REQUIRE_JWT_SIGNATURE=true` and align `KEYCLOAK_AUDIENCE`/`KEYCLOAK_ISSUER` ([Harden for production](../how-to/harden-for-production.md#4-token-validation), [Identity & tokens](identity-and-tokens.md)).
