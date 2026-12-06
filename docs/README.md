# Documentation

Technical documentation for the **ADK File Assistant** — a Gemini-powered file-management agent secured by OAuth2 Proxy, Keycloak (OIDC), and MinIO STS.

The docs are organized with the [Diátaxis framework](https://diataxis.fr/), which separates documentation into four modes with different goals. Pick the section that matches what you need right now:

| Mode | Goal | Ask yourself |
|---|---|---|
| [Tutorials](tutorials/) | **Learning** — lessons you follow end to end | *"Teach me how this works by doing it."* |
| [How-to guides](how-to/) | **Task** — recipes for a specific job | *"I need to get X done."* |
| [Reference](reference/) | **Information** — structured facts about the system | *"What exactly is the value/endpoint/behavior?"* |
| [Explanation](explanation/) | **Understanding** — discussion and rationale | *"Why is it built this way?"* |

---

## Contents

### Tutorials

| Document | What you'll learn |
|---|---|
| [First run: from clone to first chat reply](tutorials/01-first-run.md) | Start the full stack, sign in through Keycloak, and create/read/delete a file with the agent. |
| [Prove user isolation end to end](tutorials/02-prove-user-isolation.md) | Run two users side by side and verify that neither can reach the other's files — at the UI, the path guard, and the storage layer. |

### How-to guides

| Document | What you'll get done |
|---|---|
| [Run and manage the stack](how-to/run-and-manage-the-stack.md) | Start, stop, rebuild, restart, inspect logs, and reset data. |
| [Add an agent tool](how-to/add-an-agent-tool.md) | Implement a new MinIO tool in `agent.py` and expose it to the model. |
| [Configure Keycloak](how-to/configure-keycloak.md) | Manage the realm, users, redirect URIs, claims, and rotated secrets. |
| [Troubleshoot](how-to/troubleshoot.md) | Symptom-driven fixes for login, auth, SSE, Gemini, and MinIO STS failures. |
| [Harden for production](how-to/harden-for-production.md) | A checklist that moves the stack from demo defaults to a deployable configuration. |

### Reference

| Document | Contents |
|---|---|
| [Architecture](architecture.md) | Full system architecture: component responsibilities, security boundaries, request/data flow, directory map. |
| [Services](reference/services.md) | Docker Compose services, ports, dependencies, health checks, volumes, startup order. |
| [Configuration](reference/configuration.md) | Every environment variable, config file, and default (`.env`, compose, `oauth2-proxy.cfg`, Keycloak, MinIO, nginx). |
| [HTTP & streaming contract](reference/http-api.md) | Endpoints, identity headers, request/response shapes, SSE event contract, error semantics. |
| [Agent tools](reference/agent-tools.md) | The six file tools: signatures, behavior, STS credential flow, path rules. |
| [Security model](reference/security-model.md) | The four enforcement boundaries, the IAM policy, threat→control matrix, credential lifetimes, residual risks. |

### Explanation

| Document | Discusses |
|---|---|
| [Zero-trust file isolation](explanation/zero-trust-isolation.md) | Why isolation is enforced by the storage layer instead of application code, and what "provably unable" means. |
| [Design decisions](explanation/design-decisions.md) | Why raw ASGI middleware, two MinIO clients, the `proxy-user` placeholder, the API-key bridge, and more. |
| [SSE streaming](explanation/streaming.md) | The full streaming pipeline, why each nginx directive exists, and how duplicate replies are prevented. |
| [Identity & tokens](explanation/identity-and-tokens.md) | Who asserts what at each hop, token lifetimes and refresh, and the session lifecycle. |

### Long-form / auxiliary

| Document | Kind |
|---|---|
| [article.md](article.md) | In-depth build narrative: the problem, the three-boundary solution, and nine battle-tested lessons. |
| [presentation.md](presentation.md) | Slide deck used to present the project. |

---

## Suggested reading paths

- **New to the project:** [First run](tutorials/01-first-run.md) → [Architecture](architecture.md) → [Zero-trust isolation](explanation/zero-trust-isolation.md).
- **Deploying it:** [Run and manage the stack](how-to/run-and-manage-the-stack.md) → [Configuration](reference/configuration.md) → [Harden for production](how-to/harden-for-production.md).
- **Extending it:** [Agent tools](reference/agent-tools.md) → [Add an agent tool](how-to/add-an-agent-tool.md) → [HTTP & streaming contract](reference/http-api.md).
- **Debugging it:** [Troubleshoot](how-to/troubleshoot.md) → [Security model](reference/security-model.md) → [Identity & tokens](explanation/identity-and-tokens.md).
