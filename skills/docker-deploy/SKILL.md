---
name: docker-deploy
description: How to write Dockerfiles and one docker-compose.yml that starts every service with one command (Compose task, every target), and the deploy steps (Deploy task, mvp and production). Used by devops-engineer only.
---

# docker-deploy

Two tasks use this skill:
- `Compose` (every target, right after the foundation tasks): Dockerfiles, `.dockerignore`, `docker-compose.yml`, root `.env.example`. Steps 1 to 6.
- `Deploy` (`mvp` and `production`, last): `Caddyfile` when needed, `docs/deploy.md`, full verification. Steps 1, 5, 7, and 6.
- `Update Compose`: steps 1 to 6 for the changed services only.

## Steps
### 1. Read
- `docs/architecture.md`: section 3 roots, section 4 commands, section 11 services, the hosting answer.
- The `.env.example` of each root.

### 2. Write the api Dockerfile
- Multi-stage. Run as a non-root user. Expose the port in section 11.
- `fastapi` and `django`: base `python:3.12-slim`. Copy `uv` from `ghcr.io/astral-sh/uv:<pinned>`. Copy `pyproject.toml` and `uv.lock` first, then `uv sync --frozen --no-dev`, then the code.
- `django`: serve with `gunicorn`. Run `collectstatic` at build time.
- `go`: build with `golang:<pinned>-alpine`, `CGO_ENABLED=0`. Build one binary with the `serve`, `migrate`, and `seed` subcommands. Copy `migrations/`. Run on `alpine:<pinned>` (it has `wget` for the healthcheck).
- Several services sharing `internal/`: build context is the repo root, `dockerfile: <service>/Dockerfile`. Copy the root manifest and lock file, `internal/`, `external-services/`, MCP folders in use, and the service folder. Python: `uv sync --frozen --no-dev --package <service>`.
- Python external services and MCP folders are uv workspace members. Copy them before `uv sync`.

### 3. Write the web Dockerfile
- Multi-stage: install, build, run. Base: current Node LTS, major version pinned, `-alpine`.
- `next.config.ts` must have `output: "standalone"`. If not, write a handoff to frontend-engineer.
- Run `node server.js` with `HOSTNAME=0.0.0.0`.
- `NEXT_PUBLIC_API_URL` is baked in at build time. Pass it as a build arg from compose.
- Run as a non-root user.

### 4. Write `.dockerignore` per root (one at the repo root when the build context is the repo root)
- `node_modules`, `.next`, `.venv`, `__pycache__`, `.env`, `.git`, `tests`, `*.db`

### 5. Write `docker-compose.yml` and the root `.env.example`
- One file starts every service in section 11.
- `db` (`mvp` and `production`): `postgres:18`, named volume, `pg_isready` healthcheck, no published port.
- Every service: `env_file: <service-root>/.env`, so engineers add variables to their root's `.env.example` and never edit compose. Compose `environment:` only for values that wire services together (for example `DATABASE_URL` host).
- `api`: build the backend root, healthcheck on `/health`.
  - With `db`: `depends_on` db with `condition: service_healthy`.
  - Prototype: named volume for the SQLite file. `DATABASE_URL` points into it.
  - Command: migrate, then seed, then serve, using the section 4 commands. Example (`fastapi`): `sh -c "alembic upgrade head && python -m seed && uvicorn main:app --host 0.0.0.0 --port 8000"`. `go`: `sh -c "./api migrate && ./api seed && ./api serve"`.
  - Several services: only the service named in section 11 as the migration owner migrates and seeds. The others `depends_on` it healthy.
  - `SEED_MODE`: `demo` for prototype, `reference` for `mvp` and `production`.
- `ollama` (only when `docs/architecture.md` names Ollama as the AI provider):
  - Image `ollama/ollama:<pinned>`. Named volume `ollama` at `/root/.ollama`. No published port: Ollama has no auth.
  - Healthcheck: `ollama list`.
  - Environment: `OLLAMA_CONTEXT_LENGTH=8192` (the default cuts long prompts), `OLLAMA_KEEP_ALIVE=24h` (keeps the model loaded; reloading takes seconds per request).
  - GPU on a Linux host with an NVIDIA GPU: `deploy.resources.reservations.devices` with `capabilities: [gpu]`. Write it commented out in `prototype`, with a note.
  - `ollama-pull`: same image, `OLLAMA_HOST=http://ollama:11434`, entrypoint `sh -c "ollama pull <LLM_MODEL> && ollama pull <EMBEDDING_MODEL>"` (embedding only for `rag`), `depends_on` ollama healthy, `restart: "no"`.
  - `api`: `depends_on` `ollama-pull` with `condition: service_completed_successfully`. Compose `environment:` `LLM_BASE_URL=${LLM_BASE_URL:-http://ollama:11434/v1}`, so the root `.env` can override it (compose `environment:` wins over `env_file`). `extra_hosts: ["host.docker.internal:host-gateway"]`.
  - The first `docker compose up` downloads the model (about 5 GB for a 7B model). Later runs reuse the `ollama` volume.
  - macOS: Docker has no GPU access, so the container runs on CPU. Note in `docs/deploy.md` (or the root `README.md` run notes for `prototype`): for faster replies, run Ollama natively with `OLLAMA_CONTEXT_LENGTH=8192`, pull the model there, and set `LLM_BASE_URL=http://host.docker.internal:11434/v1` in the root `.env`.
- `web`: build the web root with the build arg, `depends_on` api healthy.
- `caddy` (Deploy task, own server only): ports 80 and 443, `Caddyfile` sends the domain to `web` and `/api/*` to `api`, a volume for certificates.
- `restart: unless-stopped` on every service.
- Root `.env.example`: every variable compose needs, placeholder values like `change-me`.

### 6. Verify
- `docker compose config` passes.
- `docker compose up --build -d`. Wait until every service is healthy.
- `curl` the api `/health` and the web root. Both return 200.
- Storage level 4: one list endpoint returns seeded rows.
- `docker compose down`.
- Docker not available: raise an `env` blocker (`skills/flow`) with these commands. Mark the task `blocked`, not `built`.

### 7. Write `docs/deploy.md` (Deploy task)
- Sections: Run locally, Deploy, HTTPS, Backup and restore, Update, Roll back, Logs.
- Each section is a short list of copy-paste commands. No Docker tutorial.
- Backup: `docker compose exec db pg_dump -U <user> <db> > backup.sql`. Restore: the matching `psql` command.
- Deploy: follow the hosting answer in `docs/architecture.md`.
- Target `production`: add a daily backup cron line and a restore test.
- Target `production`: add two sections.
  - Monitoring: an outside uptime check on `GET /health` every minute that alerts the owner by email after 2 failures (any uptime service the user picks), and the command that shows the last hour's errors: `docker compose logs --since 1h <service> | grep '"level":"error"'`.
  - Runbook: one entry per problem in the form `Symptom -> Check (command) -> Action (command)`. Cover: site down, a service unhealthy, disk full, database down or restore needed, slow responses, a failed deploy. Use the Roll back and Backup commands above. devops-engineer `ops` adds an entry for each new problem it meets.

## Healthcheck notes
- `python:slim` has no `curl`. Use `python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"`.
- Alpine has `wget`. Use `wget -qO- http://localhost:<port>/<path>`.

## Later changes
- After the Compose task, the service owner edits its own `Dockerfile` and `.env.example`.
- A new service, port, volume, or wiring change in `docker-compose.yml`: the owner writes a handoff to devops-engineer (`Update Compose`).

## MUST
- Use only the ports, env vars, and commands in `docs/architecture.md`.
- Pin every image tag to a version.
- Run every container we build as non-root. Third-party images (`postgres`, `ollama`) run as their image's default user.

## NEVER
- Deploy, log in to a cloud account, or spend money. Write the steps. The user runs them.
- Put secrets in a Dockerfile, in compose, or in an image.
- Publish the db or `ollama` port to the internet. Local dev may bind it to `127.0.0.1` only.
- Use the `latest` tag.
- Set `SEED_MODE=demo` in a production example.
