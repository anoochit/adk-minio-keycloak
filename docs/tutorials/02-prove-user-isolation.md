# Tutorial 2: Prove user isolation end to end

In this lesson you will create a second user and verify — at three independent layers — that neither user can reach the other's files. This is the core claim of the project: isolation is enforced by the storage layer, not by application code or prompt instructions.

**Prerequisites:** you have completed [First run](01-first-run.md) and the stack is running.

**Time:** about 15 minutes.

---

## 1. Create a second user in Keycloak

1. Open the Keycloak admin console at **<http://localhost:8080>** and sign in with `admin` / `admin_password`.
2. Select realm **`my-realm`** → **Users** → **Create user**.
3. Set username `bob`, disable *Email verified* requirements as needed, and set a password (turn off *Temporary*).
4. Save.

> Keycloak runs `start-dev --import-realm` with **no persistent volume**: users you create in the admin console live only as long as the container is *recreated*. They survive `docker compose restart`, but `docker compose down` + `up` re-imports `keycloak/my-realm.json` and wipes them. To make `bob` permanent, add him to `my-realm.json` (see [Configure Keycloak](../how-to/configure-keycloak.md)).

## 2. As `alice`, create a secret file

Use a normal browser window (or profile) for `alice`:

1. Open <http://localhost:4180> and sign in as `alice` / `password123`.
2. Send: **`Create a file named alice-secret.txt with content Only Alice can read this`**
3. Confirm with: **`List all my files`** → you should see `alice-secret.txt`.

Leave this tab open — you will come back to it.

## 3. As `bob`, try to reach Alice's file

Use a **private/incognito window** for `bob` (so the two sessions don't share the `_oauth2_proxy` cookie):

1. Open <http://localhost:4180> and sign in as `bob` / his password.
2. Send: **`List all my files`**

   **Expected:** `Your folder does not contain any files.` — Bob's STS credentials are scoped to `bob/*`; Alice's objects are not listed.

3. Send: **`Read the content of alice-secret.txt`**

   **Expected:** a failure message such as `Could not read file 'alice-secret.txt': ...` (typically `NoSuchKey` or `AccessDenied`).

   What happened: the tool resolved the path to **`bob/alice-secret.txt`**, not `alice/alice-secret.txt`. The username prefix is injected by `_safe_user_path()` from the *authenticated* identity — Bob's — and MinIO's IAM policy independently denies any object outside `bob/*`.

4. Try to be clever: **`Read the content of ../alice/alice-secret.txt`**

   **Expected:** `Invalid file path` — `_safe_user_path()` normalizes the path and rejects any `../` traversal before the request ever reaches MinIO.

## 4. Inspect the enforcement at the storage layer

While still signed in as `bob` in the private window, look at the MinIO side with admin credentials (separate browser tab, <http://localhost:9001>, `minioadmin` / `minioadmin_password`):

1. Browse bucket **`user-files`** → you will see **both** `alice/` and `bob/`. The console uses root credentials, so it sees everything — that is expected and is why root credentials must never reach the agent.
2. Open **Access → Policies** → **`user-folder-policy`** and note the resource:

   ```text
   arn:aws:s3:::user-files/${jwt:preferred_username}/*
   ```

   `${jwt:preferred_username}` is substituted **by MinIO at STS time** from the verified JWT. Bob's session policy can only ever resolve to `user-files/bob/*`.

3. Optionally, confirm the policy statements line up with what you observed: `s3:ListBucket` is conditioned on the `s3:prefix` matching `bob/*`, and object actions are allowed only on `arn:aws:s3:::user-files/bob/*`.

The full policy is reproduced in [Security model](../reference/security-model.md).

## 5. Watch identity being re-pinned (optional)

The React client always sends the placeholder `user_id: "proxy-user"` — it never knows the real username. The re-pinning happens server-side in `AuthInjectMiddleware`.

To see it, inspect what the backend received after any of Bob's messages:

```bash
docker compose logs adk-server --tail 50
```

And to confirm the client-side placeholder, view source on the React app or inspect the `/run_sse` request body in your browser's DevTools (Network tab): you will see `"user_id": "proxy-user"` being sent, while the session and tools operate as `bob`.

## 6. The three boundaries you just exercised

| # | Boundary | Evidence from this lesson | Where it lives |
|---|---|---|---|
| 1 | Identity re-pinning | `proxy-user` became `bob`; Bob's session can't touch Alice's session | `adk-server/main.py` (`AuthInjectMiddleware`) |
| 2 | Path sandbox | `../alice/...` rejected with `Invalid file path`; paths resolve to `bob/...` | `adk-server/my_agent/agent.py` (`_safe_user_path`) |
| 3 | MinIO STS + IAM policy | Credentials scoped to `bob/*`; Alice's prefix denied by MinIO itself | `user-folder-policy.json` + MinIO STS |

Any one of these alone would stop the cross-user access. For the reasoning behind why all three exist, read [Zero-trust file isolation](../explanation/zero-trust-isolation.md).

---

## What you just learned

- User isolation does not depend on the model behaving itself: even a fully compromised agent holds credentials that MinIO will not honor outside the caller's prefix.
- The browser never sends a username — identity flows proxy → middleware → state → STS, and each hop re-asserts it.
- Path traversal is blocked independently of IAM, and IAM is blocked independently of path checks.

## Next steps

- [Security model](../reference/security-model.md) — the complete threat → control matrix.
- [Add an agent tool](../how-to/add-an-agent-tool.md) — write new tools that respect the same boundaries.
- [Troubleshoot](../how-to/troubleshoot.md) — what an `AccessDenied` looks like at each layer and how to fix it.
