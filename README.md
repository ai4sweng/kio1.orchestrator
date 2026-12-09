# KIO1 Orchestrator API

KIO1 owns model requests, prompts and capabilities, chat history, uploads, workflow validation and dispatch, and telemetry. The browser UI and dummy receivers are independent projects. KIO1 builds without either checkout.

## Requirements

Python 3.10+ for local development; Docker for container deployment; either a reachable external Ollama service or a Groq/OpenRouter account and API key. Select `provider` and `model` in [config.json](config.json). Ollama remains the default; Docker examples use `http://host.docker.internal:11434` on Linux through the host-gateway mapping. See [hosted-provider setup](docs/configuration.md#groq-and-openrouter) for secure key entry, example models, and Docker forwarding. Hosted providers do not require Ollama.

## Build and Run

Run commands from this project root with the selected provider configured and reachable:

```bash
make build
make run
```

`make run` automatically creates missing storage directories and the shared Docker network. The container runs as UID 1000; ensure its mounted storage directories are writable by that UID and configuration is readable. Never use `chmod 777`. The default Ollama URL is `http://host.docker.internal:11434`, so no URL argument is needed for the default setup.

This starts the API as `kio1` on `kio1-network`, without publishing a host port. By default, KIO1 mounts `agents.example.json`, enabling the **Run workflow** button for the KIO2-KIO13 dummy receivers. Start the dummy-kios project as well to dispatch tasks; without it, the button appears but dispatch cannot reach its receivers. In separate terminals, run `make build` followed by `make run` from the dummy-kios project and the UI project. Open **http://127.0.0.1:5000**, served by UI. All three run commands create the same network if absent; all launch commands require built images. Startup order is flexible, but wait for KIO1 model preload before using UI. Reload UI if its initial settings request failed.

To disable workflow dispatch, run `make run AGENT_CONFIG=`. Chat, history, uploads, and plan generation remain available through UI without receivers.

### Optional Workflow Dispatch

The bundled dummy registry is used by default. To use a different trusted registry, retain an existing `agents.json` or create one from the example, then launch with its path:

```bash
make run AGENT_CONFIG=agents.json
```

Registry selection is explicit and is never inferred from an LLM response. The bundled [agents.example.json](agents.example.json) matches the dummy service DNS names; adapt trusted endpoints when using real agents. Generating a plan does not execute it; dispatch still requires operator approval in UI.

### Optional Connectivity Check

After building, you can check Ollama connectivity before launching KIO1:

```bash
make ollama-check
```

This is a diagnostic, not a required startup command. For a different Ollama endpoint, pass `OLLAMA_URL` to both the check and launch commands, for example `make run OLLAMA_URL=http://ollama:11434` when that container exists on the shared network.

### Separate Ollama Container

To run a dedicated Ollama alongside existing installations, create it on the shared Docker network without publishing a host port:

```bash
make docker-network
docker run -d --name kio1-ollama \
  --network kio1-network \
  --restart unless-stopped \
  -v kio1-ollama-models:/root/.ollama \
  ollama/ollama
```

```bash
docker exec kio1-ollama ollama pull ministral-3:8b
docker exec kio1-ollama ollama list
```

The model is downloaded separately after the container starts, not during `make server-build`. The named volume persists models across container recreation and uses the Docker daemon's storage filesystem. Check `docker info --format '{{.DockerRootDir}}'` and its filesystem if models need to reside on `/data`. The example uses CPU; GPU access requires additional Docker and host configuration. If using a custom `KIO1_NETWORK`, use that same network in both commands.

In the local `config.json`, select the matching model and endpoint while retaining the other settings:

```json
"provider": "ollama",
"model": "ministral-3:8b",
"endpoint": "http://kio1-ollama:11434"
```

The Makefile overrides the configured endpoint, so pass `OLLAMA_URL` when launching or checking connectivity. Build KIO1, remove its previous container if one exists, and start it:

```bash
make server-build
make ollama-check OLLAMA_URL=http://kio1-ollama:11434
# If a previous kio1 container exists:
make down
make server-run OLLAMA_URL=http://kio1-ollama:11434
make logs
```

`make down` removes the KIO1 container, not its image or host-mounted data. KIO1 preloads the model before its API starts. The Ollama container has a separate name and model volume, but still shares the host's compute resources with other workloads.

### Local Python Development

```bash
make install
source .venv/bin/activate
python main.py
```

Local startup binds the API to `127.0.0.1:5000`, not a browser page. Set `KIO1_WEB_HOST` and `KIO1_WEB_PORT` if needed. A Docker UI cannot reach a loopback-only host API; use the all-container workflow unless configuring trusted host access deliberately.

## Configuration and Persistence

Docker mounts [config.json](config.json) read-only and mounts `chats/`, `logs/`, and `assets/` from this project. Existing files stay in place and are not migrated or reset. Paste a Groq/OpenRouter key into `api_key` in the local config; no shell export is required. Keep this file untracked and private; it is excluded from image builds. `AGENT_CONFIG` mounts the selected existing registry read-only. Agent tokens remain environment-based; use an appropriate Docker environment file for real agents, never store secrets in source or image layers.

`OLLAMA_URL` overrides the model endpoint for Docker commands. `KIO1_NETWORK` overrides the shared network; configure the same name in UI (`KIO_NETWORK`) and dummy-kios (`KIO_DUMMY_NETWORK`). See [Configuration](docs/configuration.md) and [Deployment](docs/deployment.md) for endpoint checks, host binding, and AWS operation.

## Verification

```bash
make install
source .venv/bin/activate
make ci
make test-cov
```

The tests mock Ollama and exporters and use temporary data. Neither UI nor dummy source is needed. `make ci` is non-mutating: format check, lint, typecheck, and unit tests. See [Development](docs/development.md) for implementation guidance.

## Operations and Safety

On the server, run `make server-build && make server-run`. These are aliases for `make build` and `make up`: KIO1 starts detached with `unless-stopped` and keeps running after SSH logout. To select a custom registry, run `make server-run AGENT_CONFIG=agents.json`. See [Deployment](docs/deployment.md#aws-and-detached-operation) for the full three-project setup.

Use `make logs` and `make status` to check KIO1. `make stop` keeps the container for `make kio1-start`; `make down` stops and removes it without deleting the image, shared network, or host-mounted data. Build changes do not update running containers. To replace the container without keeping it for rollback, run `make server-build && make down && make server-run`.

Health at `/health` reports a started API, not current Ollama or receiver readiness. `/api/settings` returns only model name, workflow-enabled status, and capabilities. Existing API payloads, locks, approval requirements, timeouts, and task contracts are preserved. KIO1 still has one shared operator session, no authentication, no durable workflow queue, and no automatic task recovery. Do not increase worker count: state and locks are process-local.

Do not expose UI or API publicly without authenticated access. Keep Ollama and receivers private. Nginx must never retry workflow requests automatically. Logs can contain queries, model replies, and task data; protect storage. Dummy success means delivery only, never actual work or flight execution.

## Documentation

- [Architecture](docs/architecture.md)
- [API Reference](docs/api-reference.md)
- [Workflow Contract](docs/workflow-contract.md)
- [Observability](docs/observability.md)
- [Chat History](docs/chat-history.md)
- [Migration and Verification Report](docs/project-split.md)

The guide in [archive](docs/archive/monorepo-readme.md) is retained only as historical reference. Its combined deployment commands are obsolete.
