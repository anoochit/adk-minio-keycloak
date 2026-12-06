# How to add an agent tool

Add a new file-management tool to the Gemini agent in `adk-server/my_agent/agent.py` and make it callable from chat.

**What you need:** the stack running ([Run and manage the stack](run-and-manage-the-stack.md)), and a tool idea that operates on the caller's own folder.

---

## 1. Understand the tool contract

Every tool is a plain Python function that:

- receives its arguments as regular parameters (ADK derives the JSON schema from the signature and type hints);
- receives a `tool_context: ToolContext` parameter (ADK injects it — do not pass it from the model);
- returns a **string** — the agent's instruction mandates plain-text replies, so return plain text, not markdown or dicts;
- gets identity from **`tool_context.state`**, never from user input:

  ```python
  jwt_token = tool_context.state["keycloak_token"]   # injected by AuthInjectMiddleware
  username = tool_context.state["username"]          # injected by AuthInjectMiddleware
  ```

## 2. Write the function

Follow the existing pattern: get a user-scoped client, sanitize the path, perform the operation, catch exceptions and return a readable error string (raising would surface as a model-visible crash rather than a graceful message).

Example — a `get_file_size` tool:

```python
def get_file_size(filename: str, tool_context: ToolContext) -> str:
    try:
        client, _, username = _get_user_minio_client(tool_context)
        object_name = _safe_user_path(username, filename)
        stat = client.stat_object(MINIO_BUCKET, object_name)
        return f"File '{filename}' is {stat.size} bytes (last modified: {stat.last_modified})."
    except Exception as e:
        return f"Could not stat file '{filename}': {str(e)}"
```

Rules that keep the security model intact:

| Rule | Why |
|---|---|
| Always run filenames through `_safe_user_path(username, filename)` | Blocks `../` traversal; pins the object under `{username}/`. |
| Use the client from `_get_user_minio_client(tool_context)` | Credentials are STS-minted per request and scoped to the caller's prefix. Never construct a `Minio(...)` client with root/admin keys. |
| Don't trust `username` from the model or the request | It is already re-pinned by `AuthInjectMiddleware`; state is the source of truth. |
| Return error strings, don't raise | Matches the existing six tools and keeps failures conversational. |

## 3. Register it

Append the function to the `tools=[...]` list of `root_agent` at the bottom of `agent.py`:

```python
root_agent = Agent(
    name="minio_assistant",
    model="gemini-3.5-flash",
    ...
    tools=[
        list_my_files,
        upload_text_file,
        read_text_file,
        delete_file,
        get_download_link,
        get_upload_link,
        get_file_size,      # <-- new
    ],
)
```

The tool's name in the model's schema is the function name — pick a descriptive, snake_case name (e.g. `get_file_size`, not `stat`). A docstring becomes the description the model reads:

```python
def get_file_size(filename: str, tool_context: ToolContext) -> str:
    """Return the size and last-modified time of a file in the user's folder."""
    ...
```

## 4. Rebuild and test

```bash
docker compose up --build -d adk-server
```

In the chat UI, ask e.g.:

> *Create a file named hello.txt with content Hello* — then — *How big is hello.txt?*

If the tool isn't picked up, confirm the container actually rebuilt (`docker compose logs adk-server`) and that the function is in the `tools` list.

## 5. If your tool needs new configuration

1. Add the variable to the `environment:` block of `adk-server` in `docker-compose.yaml` (and to `.env` if it is a secret).
2. Read it with `os.getenv("YOUR_VAR", "default")` at module top level, alongside the existing `MINIO_*` settings.
3. Document it in [Configuration](../reference/configuration.md).

## 6. Optional: verify isolation for your tool

Repeat the cross-user check from [Prove user isolation](../tutorials/02-prove-user-isolation.md) with your tool: as `bob`, ask for a file you know exists only under `alice/`. It must fail with `AccessDenied`/`NoSuchKey`, and any traversal input must be rejected by `_safe_user_path`.

---

## Checklist

- [ ] Function signature uses type hints and includes `tool_context: ToolContext`
- [ ] Path passes through `_safe_user_path`
- [ ] Credentials come from `_get_user_minio_client`
- [ ] Returns a plain-text string on both success and failure
- [ ] Added to `root_agent.tools`
- [ ] Container rebuilt with `--build`
- [ ] Cross-user access tested and denied

See also: [Agent tools reference](../reference/agent-tools.md) for the existing six tools' exact behavior.
