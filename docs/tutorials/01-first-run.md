# Tutorial 1: First run — from clone to first chat reply

In this lesson you will start the entire stack, sign in through Keycloak, and have the agent create, list, read, and delete a file in your personal storage folder. By the end you will have seen every major component do its job once.

**Prerequisites**

- Docker with Docker Compose
- A Google Gemini API key (`AIza...`)

**Time:** about 15 minutes (most of it waiting for the first image build).

---

## 1. Configure the Gemini key

Create a `.env` file in the repository root:

```bash
GOOGLE_GENAI_API_KEY=AIza...
```

The `adk-server` container reads this file through compose's `env_file`. Nothing else needs to be edited for a first run: the Keycloak realm, the OAuth2 Proxy client secret, and the cookie secret are all pre-configured in the repository for local use.

> The committed secrets are **demo values**. See [Harden for production](../how-to/harden-for-production.md) before deploying anywhere beyond your machine.

## 2. Start everything

```bash
docker compose up --build -d
```

The first build compiles the Python backend and the Vite frontend, so it takes a few minutes. Startup is health-gated and proceeds in this order:

1. **keycloak** — starts and imports `keycloak/my-realm.json` (waits for its TCP health check on `:8080`).
2. **minio** — starts only after Keycloak is healthy, because it needs the OIDC discovery document to mint STS tokens.
3. **minio-init** — a one-shot job that creates the `user-files` bucket and the `user-folder-policy` IAM policy.
4. **adk-server** and **react-web** — the agent backend and the frontend/nginx container.
5. **oauth2-proxy** — starts last, once Keycloak is healthy and both app containers are up.

Watch it settle:

```bash
docker compose ps
```

Wait until every container shows `running` (the `minio-init` job will exit `0` — that is success). If something keeps restarting, jump to [Troubleshoot](../how-to/troubleshoot.md).

## 3. Sign in

Open **<http://localhost:4180>** in your browser.

- OAuth2 Proxy intercepts the request, finds no session cookie, and redirects you to Keycloak.
- Sign in with the pre-created test user: **`alice` / `password123`**.
- Keycloak redirects back to `/oauth2/callback`, the proxy encrypts the session into an `_oauth2_proxy` cookie, and forwards you to the React app with identity headers attached.

You should land on the chat UI with the badges *Keycloak Authenticated* and *MinIO STS Scoped* in the header.

## 4. Talk to the agent

Try these prompts one at a time (or click the suggestion chips):

1. **`Create a file named hello.txt with content Hello from ADK`**
2. **`List all my files`**
3. **`Read the content of hello.txt`**
4. **`Get a download link for hello.txt`**
5. **`Delete hello.txt`**

What happens behind each reply, in order:

- The React client ensures an ADK session exists, then POSTs to `/run_sse`.
- OAuth2 Proxy validates the cookie and injects `X-Forwarded-Access-Token` + `X-Forwarded-Preferred-Username`.
- `AuthInjectMiddleware` in `adk-server/main.py` re-pins the identity onto the request and injects `keycloak_token` + `username` into the agent's state.
- The agent's tool exchanges the JWT for **15-minute MinIO STS credentials** scoped to `alice/*` and performs the S3 operation.
- The reply streams back as SSE deltas and renders token by token.

The reply text should appear exactly once, in plain text (the agent is instructed not to use markdown).

## 5. Verify the file really exists

Open the **MinIO Console** at **<http://localhost:9001>`** and sign in with `minioadmin` / `minioadmin_password`.

- Browse bucket **`user-files`** → you should see a folder **`alice/`** containing `hello.txt`.
- The object key is `user-files/alice/hello.txt` — the `{username}/` prefix is what isolates you from other users.

(If you deleted `hello.txt` in step 4, create it again before inspecting, or just browse the empty `alice/` prefix.)

## 6. Sign out

Click **Sign Out** in the header. The app clears its session id, asks OAuth2 Proxy to drop the cookie (`/oauth2/sign_out`), and finally redirects through Keycloak's end-session endpoint so the SSO session is revoked too.

---

## What you just learned

| Component | What it did |
|---|---|
| OAuth2 Proxy (`:4180`) | Owned the session cookie and injected identity headers; the browser never saw a token. |
| Keycloak (`:8080`) | Authenticated `alice` and issued the JWT used everywhere downstream. |
| React + nginx (`:80`) | Served the UI and reverse-proxied `/apps`, `/run`, `/run_sse` to the backend with SSE buffering disabled. |
| `AuthInjectMiddleware` | Re-pinned the caller's identity and passed the token into the agent's state. |
| ADK agent + Gemini | Chose the right tool and produced the plain-text reply. |
| MinIO STS (`:9000`) | Minted credentials valid only for `alice/` — enforced by MinIO itself, not by application code. |

## Next steps

- [Prove user isolation end to end](02-prove-user-isolation.md) — add a second user and watch the boundaries reject cross-user access.
- [Run and manage the stack](../how-to/run-and-manage-the-stack.md) — day-to-day operations.
- [Architecture](../architecture.md) — the full picture with diagrams.
