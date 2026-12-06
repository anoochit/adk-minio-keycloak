# Reference: Agent tools

The agent (`minio_assistant`, model `gemini-3.5-flash`) exposes six tools, all defined in `adk-server/my_agent/agent.py`. Every tool operates exclusively within the caller's `{username}/` prefix.

## Tool catalog

| Tool | Signature | Returns |
|---|---|---|
| `list_my_files` | `(tool_context)` | Bullet lines `- <name> (<n> bytes)` for each object under `{username}/`, or `Your folder does not contain any files.` |
| `upload_text_file` | `(filename: str, content: str, tool_context)` | `File '<filename>' saved successfully.` — creates/overwrites a UTF-8 `text/plain` object |
| `read_text_file` | `(filename: str, tool_context)` | File contents as a UTF-8 string |
| `delete_file` | `(filename: str, tool_context)` | `File '<filename>' deleted successfully.` / `File '<filename>' not found in your folder.` (pre-checked via `stat_object`) |
| `get_download_link` | `(filename: str, tool_context)` | `Download link for '<filename>' (valid for 10 minutes): <url>` — presigned GET |
| `get_upload_link` | `(filename: str, tool_context)` | `Presigned upload URL for '<filename>': <url>` — presigned PUT (10 min) |

All tools return **plain text strings** (the agent instruction forbids markdown) and **catch all exceptions**, returning an error string such as `Could not read file '<name>': ...` instead of raising.

## Shared mechanics

### Identity source: `tool_context.state`

| State key | Set by | Content |
|---|---|---|
| `keycloak_token` | `AuthInjectMiddleware` (`state_delta`) | The caller's Keycloak access token |
| `username` | `AuthInjectMiddleware` (`state_delta`) | The re-pinned authenticated username |

A tool that finds neither raises `ValueError("Token or user information not found. Please log in via Keycloak again.")` — surfaced to the model as a tool error string.

### Credential acquisition: `_get_user_minio_client`

Each tool call performs a fresh STS exchange:

```text
boto3 STS client → AssumeRoleWithWebIdentity(
    RoleArn            = MINIO_ROLE_ARN,          # arn:minio:iam:::role/<generated>
    RoleSessionName    = "adk-{username}"[:64],
    WebIdentityToken   = keycloak_token,
    DurationSeconds    = 900,                     # 15 minutes
)
```

MinIO verifies the JWT against Keycloak's OIDC discovery/JWKS and returns temporary `AccessKeyId` / `SecretAccessKey` / `SessionToken` governed by `user-folder-policy` — i.e. scoped to `{preferred_username}/*`.

The function returns **two clients plus the username** (dual-client pattern):

| Client | Endpoint env | Used for |
|---|---|---|
| `internal_client` | `MINIO_ENDPOINT` (`minio:9000`) | Backend operations: `list_objects`, `put_object`, `get_object`, `stat_object`, `remove_object` |
| `public_client` | `MINIO_PUBLIC_ENDPOINT` (`localhost:9000`) | **Only** `presigned_get_object` / `presigned_put_object` — URLs the browser can actually reach |

`MINIO_USE_SSL` controls TLS for both. Region is fixed to `us-east-1` (MinIO's default).

### Path sandbox: `_safe_user_path(username, filename)`

Every object key passes through this function:

1. `safe_user = posixpath.basename(username.strip())` — rejects empty, `.`, `..` usernames.
2. Strip leading `/` from the filename; if it already starts with `{username}/`, strip that prefix too (idempotent for users who paste full paths).
3. `posixpath.normpath(raw)` — collapse `.`/`..`/duplicate separators.
4. Reject if the result is empty, `.`, `..`, starts with `../`, or contains a `/../` segment.
5. Return `f"{safe_user}/{normalized}"`.

**Effect:** `../../alice/secret.txt`, `/etc/passwd`, `alice/../bob/x` all fail with `ValueError("Invalid file path")`; `notes.txt` becomes `bob/notes.txt` for user `bob`.

### Error-handling convention

```python
try:
    ...operation...
    return "<success message>"
except Exception as e:
    return "<failure prefix>: {str(e)}"
```

`delete_file` adds a `stat_object` pre-check so a missing file yields a friendly *not found* rather than an S3 error string.

## Agent definition

| Property | Value |
|---|---|
| `name` | `minio_assistant` |
| `model` | `gemini-3.5-flash` |
| `description` | `Personal file management assistant on MinIO` |
| `instruction` | Use the tools to list/read/upload/delete/link files; **never access files outside the user's folder**; **plain-text output only** (no markdown headings, bold, lists, code blocks, or links) |
| Discovery | ADK loads the agent from `adk-server/my_agent/` (`agents_dir="."`); app name = `my_agent` |

The instruction is a **prompt-level** guardrail, not a security boundary: enforcement is `_safe_user_path` + STS IAM ([Security model](security-model.md)).

## Adding tools

See [How to add an agent tool](../how-to/add-an-agent-tool.md). Non-negotiables: `tool_context: ToolContext` parameter, `_get_user_minio_client` for credentials, `_safe_user_path` for any filename, string return, registration in `root_agent.tools`.

## Adding environment variables

New `MINIO_*`-style settings follow the existing pattern: module-level `os.getenv` with a default at the top of `agent.py`, value supplied via the compose `environment:` block, documented in [Configuration](configuration.md).
