# Explanation: SSE streaming

*How a Gemini token gets from the model to the pixel — and why the plumbing has four buffers, one of which is deliberately broken on purpose.*

---

## Why streaming at all

A file-management turn typically involves: STS exchange → S3 operation → model inference. The user waits through all of it. Server-Sent Events let the first character render the moment the model produces it, turning a 3–8 second silence into visible progress. The cost: every hop between model and browser must be **pass-through** — any component that buffers breaks the illusion.

## The pipeline

```text
Gemini token
   │
   ▼
ADK (uvicorn :8000)          emits SSE events: partial=true deltas … partial=false full text
   │
   ▼
nginx (react-web :80)        proxy_buffering off / proxy_cache off — must not hold chunks
   │
   ▼
oauth2-proxy (:4180)         transparent reverse proxy for the upstream
   │
   ▼
browser fetch reader         TextDecoder + line buffer → JSON parse
   │
   ▼
React state                  onToken appends / onFinal replaces
```

Each arrow is a place latency or duplication can creep in. The config's odd choices exist to keep every arrow honest.

## The event contract

ADK's `/run_sse` emits one JSON object per SSE `data:` line. The relevant shapes:

| Event | Meaning | Correct client behavior |
|---|---|---|
| `partial: true`, `content.parts[].text` | Incremental delta — **append** | `onToken(chunk)` → `reply += chunk` |
| `partial: false`, same text again | The complete turn text, repeated in full | `onFinal(fullText)` → `reply = fullText` (**replace**) |
| events with no text parts | Tool calls, state changes | `onToolEvent` (ignored for rendering) |
| `data: [DONE]` | Terminator | skip |

### Why the final event *replaces* instead of appends

ADK deliberately re-sends the **entire** reply after the deltas — a recovery mechanism so a client that missed deltas still ends up with the right text. A naive client that appends everything renders:

```text
Hello! Hello! Hello!Hello!Hello! …        ← the duplicate-reply bug
```

The fix in `adkStream.ts` is a three-way branch:

1. `partial === true` → set `sawDelta`, append.
2. `partial === false` **and** `onFinal` provided → **replace** the accumulated text (deltas may already be on screen; replacement converges to the same final string, so nothing visibly changes — it just guarantees correctness).
3. `partial === false` with **no** `onFinal` and no prior deltas (single-shot reply) → append once.

If deltas already rendered the text and there's no `onFinal`, the final event is **dropped** — appending it would duplicate. This logic is the direct source of the README's "Reply text appears twice" troubleshooting entry.

## Why nginx needs three special directives

| Directive | Failure without it |
|---|---|
| `proxy_buffering off` | nginx accumulates upstream chunks and flushes on size/time thresholds — the user reads nothing until the reply ends (or a buffer fills) |
| `proxy_cache off` | Response caching could serve a stale "stream" or interfere with chunked delivery |
| `proxy_read_timeout 300s` | Default is 60 s; a long tool chain (STS + S3 + model) can exceed it mid-stream → connection cut, partial reply |

Plus two more that aren't about buffering but about *reaching* the upstream:

| Directive | Failure without it |
|---|---|
| `resolver 127.0.0.11 valid=10s ipv6=off` + variable `proxy_pass $adk_upstream` | nginx resolves `adk-server` **once at startup**. Recreate the container → new IP → nginx keeps the dead address → `502 Bad Gateway` until nginx restarts. The `set $adk_upstream` variable form forces re-resolution through the Docker DNS resolver every 10 s. |
| `proxy_set_header Host $http_host` | `$host` **strips the port**. ADK's origin gate compares `Origin: http://localhost:4180` against `Host: http://localhost` → mismatch → `403`. `$http_host` keeps `:4180`. (The same gate needs the origin listed in `ALLOWED_ORIGINS`.) |

`chunked_transfer_encoding on` keeps the response framed as chunks so the browser's reader gets progressive reads.

## The client's line buffering

SSE frames and TCP reads don't align. `adkStream.ts` handles this with a classic incremental parser:

```text
buffer += decoder.decode(value, { stream: true })   ← UTF-8 safe across chunk boundaries
lines   = buffer.split("\n")
buffer  = lines.pop()                               ← keep the (possibly incomplete) last line
for each complete line → if it starts with "data:" → JSON.parse
```

Details worth noting:

- **`TextDecoder(..., { stream: true })`** — a multi-byte character (Thai text, emoji) split across two network reads would otherwise decode to replacement characters.
- **Keep the last line** — `data: {"partial":true,"content` may arrive in one read and `"...text":"..."}` in the next; parsing early would throw.
- **`payload.content.parts ?? payload.event.content.parts`** — tolerates both event shapes ADK emits (envelope-wrapped and flat).
- **Errors never throw past the reader** — everything funnels to `onError`, and the UI maps `401`/`expired` messages to a "refresh to log in again" hint rather than a raw stack.

## Where the reply actually renders

`chatBox.tsx` holds `messages: Message[]`. Each turn creates an empty assistant message, then:

- `onToken` → `map` over messages, append the chunk to *that* message id;
- `onFinal` → same `map`, but assign `text = fullText`;
- `onError` → assign the error string to the message;
- `onDone` → `setLoading(false)`.

Per-message ids matter: overlapping turns (or a retry) can't clobber each other's text.

## Session ensure: the 409 that isn't an error

Before every stream, `ensureAdkSession` POSTs to `/apps/my_agent/users/{user}/sessions/{id}`. The first call in a tab creates it; every subsequent call hits an existing session → ADK answers `409 Conflict`. The client treats **409 as success** (the ensure precondition already holds) and only throws for other non-2xx. This is why "409 Conflict" appears in troubleshooting as *expected behavior*, not a bug.

## End-to-end latency budget (typical)

| Segment | Cost |
|---|---|
| Proxy cookie validation | ~1 ms |
| Middleware body drain + rewrite | <1 ms |
| Session ensure round-trip | one extra request per message (cached session, no model call) |
| STS exchange (inside the tool) | ~10–50 ms |
| S3 operation | ~5–20 ms |
| Model first token | the dominant term — which is exactly why streaming exists |

## Debugging streaming

| Symptom | Likely layer | See |
|---|---|---|
| Reply appears only at the end | nginx buffering regressed | [Troubleshoot](../how-to/troubleshoot.md#streaming-stalls-or-buffers-until-the-end) |
| Reply text duplicated | final event appended instead of replaced | [Troubleshoot](../how-to/troubleshoot.md#reply-text-appears-twice-in-the-chat-hello-hello) |
| `502` after recreating adk-server | stale upstream IP | [Troubleshoot](../how-to/troubleshoot.md#502-bad-gateway-after-recreating-adk-server) |
| `403` on `/run_sse` | origin/Host gate | [Troubleshoot](../how-to/troubleshoot.md#403-from-run-or-run_sse) |
| Connects, then silence | disconnect handshake / replay receive bug | [Design decisions](design-decisions.md#1-raw-asgi-middleware-instead-of-basehttpmiddleware) |
| Cuts off after ~60 s | read timeout | this page, table above |

The wire-level contract is catalogued in [HTTP & streaming contract](../reference/http-api.md).
