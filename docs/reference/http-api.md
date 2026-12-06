# Reference: HTTP & streaming contract

The wire contract between the browser, nginx, and `adk-server`. Endpoints are Google ADK's FastAPI routes (`get_fast_api_app`), reached only through the proxy chain:

```text
browser → oauth2-proxy:4180 → react-web nginx:80 → adk-server:8000
```

---

## Required identity headers

Set by OAuth2 Proxy on every upstream request (`pass_access_token`, `pass_user_headers`) and forwarded by nginx:

| Header | Set by | Read by | Meaning |
|---|---|---|---|
| `X-Forwarded-Access-Token` | oauth2-proxy | `AuthInjectMiddleware` | The Keycloak access token (JWT). **Required** — absence → `401`. |
| `X-Forwarded-Preferred-Username` | oauth2-proxy (from `preferred_username` claim) | `AuthInjectMiddleware` | Authenticated username; primary identity source. |
| `X-Forwarded-User` | oauth2-proxy (fallback) | `AuthInjectMiddleware` | Fallback identity header. |

If neither username header is present, the middleware falls back to decoding `preferred_username` (or `sub`) from the JWT **without signature verification** unless `REQUIRE_JWT_SIGNATURE=true`.

**No other request element is trusted for identity** — the path segment, body `user_id`, and client-supplied headers are all re-pinned or overridden server-side.

## Endpoints

### `POST /apps/{app}/users/{user}/sessions/{session_id}` — ensure session

Called by `ensureAdkSession()` before the first turn (and on every `streamMessageToAgent`).

| Aspect | Value |
|---|---|
| `app` | `my_agent` (matches `adk-server/my_agent/`) |
| `user` | The React client sends the placeholder `proxy-user`; **the middleware rewrites it** to the authenticated username |
| `session_id` | UUID generated client-side, stored in `sessionStorage.adk_session_id` |
| Body | `{"state": {}}` |
| Success | `2xx` |
| `409 Conflict` | Session already exists — **treated as success** by the client (an "ensure" that already holds) |
| Other non-2xx | Throws `Failed to ensure ADK session: HTTP <code> — <body>` |

### `POST /run` — non-streaming turn

Same body shape as `/run_sse` with `streaming` omitted/false; returns a JSON array of events. The middleware rewrites `user_id` and injects state exactly as for `/run_sse`.

### `POST /run_sse` — streaming turn

The endpoint the UI uses for every reply.

**Request body** (as sent by `adkStream.ts`):

```json
{
  "app_name": "my_agent",
  "user_id": "proxy-user",
  "session_id": "<sessionStorage uuid>",
  "streaming": true,
  "new_message": {
    "role": "user",
    "parts": [{ "text": "List my files" }]
  }
}
```

**Server-side rewrites applied by `AuthInjectMiddleware` before the route sees the body:**

| Field | Action |
|---|---|
| `user_id` | Overwritten with the authenticated username |
| `state_delta.keycloak_token` | Set to the `X-Forwarded-Access-Token` value |
| `state_delta.username` | Set to the authenticated username |

`state_delta` is ADK's session-state channel; the agent's tools read these keys from `tool_context.state`.

**Response:** `text/event-stream` (SSE).

## SSE event contract

Each event is a `data:` line carrying a JSON object:

| Event | Client handling (`adkStream.ts`) |
|---|---|
| `partial: true` with `content.parts[].text` (or `event.content.parts[]`) | **Append** each text chunk via `onToken` (streaming delta) |
| `partial: false` (or absent) with full text | **Replace** the reply via `onFinal(fullText)` — never append; ADK repeats the complete text after the deltas |
| No text parts (tool/state events) | Routed to `onToolEvent`; ignored for rendering |
| `data: [DONE]` | Skipped |
| Stream end | `onDone` → clears the loading state |
| Network/parse error | `onError` — the UI maps messages containing `expired`/`401`/`Token has expired` to a "refresh to log in again" hint |

**Client-side parsing details:**

- Chunks are accumulated in a buffer and split on `\n`; the final partial line is retained across reads (SSE frames may span TCP chunks).
- `TextDecoder(..., { stream: true })` handles multi-byte UTF-8 split across chunks.
- Text extraction accepts both `payload.content.parts` and `payload.event.content.parts` shapes.

A correct consumer must append deltas and replace on final — appending both duplicates the reply. See [SSE streaming](../explanation/streaming.md).

## Path & identity rewriting rules

`AuthInjectMiddleware` (raw ASGI, wraps the ADK app) applies, in order:

| # | Condition | Action |
|---|---|---|
| 1 | Scope type ≠ `http` | Pass through (WebSocket etc.) |
| 2 | Method `OPTIONS` or path `/docs` / `/openapi.json` | Pass through (CORS preflight, API docs) |
| 3 | Missing `X-Forwarded-Access-Token` | **401** `{"detail": "Missing X-Forwarded-Access-Token from OAuth2 Proxy"}` |
| 4 | JWT invalid (`REQUIRE_JWT_SIGNATURE=true`) | **401** `{"detail": "Invalid Access Token: ..."}` |
| 5 | No resolvable username | **401** `{"detail": "Missing username in OAuth2 Proxy headers or token claims"}` |
| 6 | Path matches `^/apps/{app}/users/{user}(/...)?$` and `user` ≠ authenticated username | Rewrite the `{user}` segment (path + `raw_path`) |
| 7 | `POST /run` or `/run_sse` | Drain body → JSON-decode → set `user_id`, inject `state_delta` → replay rewritten body downstream |
| 8 | Anything else | Pass through |

Non-JSON bodies on `/run`/`/run_sse` pass through unmodified (nothing safe to rewrite).

**Middleware ordering:** CORS is added *after* auth (`add_middleware` prepends), so CORS is **outermost** and stamps CORS headers on the middleware's 401 responses.

## Error semantics

| Status | Source | Meaning |
|---|---|---|
| `401` + `{"detail": ...}` | `AuthInjectMiddleware` | Missing/invalid token or username (returned as `JSONResponse`, never raised as `HTTPException`) |
| `403` | ADK origin gate | `Origin` not in `ALLOWED_ORIGINS`, or `Origin`/`Host` mismatch (often a stripped port in `Host`) |
| `409` | ADK session create | Session already exists — success for "ensure" |
| `404` | ADK | Session/user not found — e.g. a session id belonging to another user (identity re-pinning makes cross-user session reuse fail here) |
| `502` | nginx | Upstream unreachable — usually a stale `adk-server` IP (see [Troubleshoot](../how-to/troubleshoot.md#502-bad-gateway-after-recreating-adk-server)) |

## CORS

`CORSMiddleware` on `adk-server` allows origins in `ALLOWED_ORIGINS` (code default: `localhost`/`127.0.0.1` on `4180` and `5173`), with `allow_credentials=true`, all methods and headers. The browser only ever talks to the proxy origin (`:4180`), so CORS mainly serves the Vite dev server case.

## Streaming timeouts

| Layer | Setting | Value |
|---|---|---|
| nginx → adk-server | `proxy_read_timeout` | `300s` |
| STS credentials | `DurationSeconds` | `900` (15 min) |
| Presigned URLs | `expires` | 10 min |

## Not reachable through the proxy

nginx only proxies `^/(apps|run|run_sse)(/|$)`; `/docs`, `/openapi.json`, and other ADK routes are **not** exposed via `:4180`. The middleware's skip-list covers them for direct-container access only (development). Do not publish `adk-server:8000` to make them reachable — see [Harden for production](../how-to/harden-for-production.md#3-network-exposure).
