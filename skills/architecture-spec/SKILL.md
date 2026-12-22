---
name: architecture-spec
description: Template and checklist for docs/architecture.md and the project skeleton. Used by the architect only.
---

# architecture-spec

Output: `docs/architecture.md` and the skeleton. Keep the document under 150 lines.
Engineers read only `docs/architecture.md`, so copy into it everything they need from `skills/stack-defaults`.

## Steps
### 1. Fill the template
- Fill every section. Write `none` or `n/a` instead of leaving one empty.
### 2. Copy from stack-defaults
- Section 3: the repo layout mode from `skills/stack-defaults`, Repo layout, and the tree of each root you use, including a `Dockerfile` in every backend and web app root.
- Section 4: the commands of each root you use, including the seed command when storage is level 4.
- Section 11: the services of the target from `skills/stack-defaults`, Containers.
### 3. Check the list
- One stack choice per layer.
- Section 5 maps every context in `docs/domain.md` to its code. Entities live in `docs/domain.md`, columns in `docs/schema.md`.
- Every choice in ADR, Decisions has an ADR, and its line in sections 1 to 3 names it.
- Section 11 names every service with its port, env vars, healthcheck, and start command.
- Auth, error format, logging format, config rule are written.
- Every NFR-NN and RISK-NN in `docs/prd.md` has its line in section 1. A need the design cannot meet goes to section 12, Limits.
- How to run locally is written.
### 4. Build the skeleton (first design only, never on reverse-engineered code)
- Create folders, config stubs, `.env.example`.
- Create each root's dependency manifest with the stack's base packages from `skills/stack-defaults`, plus the database driver, ORM or query tool, migration tool, and UUIDv7 package when storage is level 4.
- Backend: the config and logging stubs of the stack (`fastapi`: `api/config.py`, `api/logger.py`; `go`: `api/config.go`, `api/logger.go`; several services: `internal/config/`, `internal/logging/`) that load and log correctly.
- External services: `external-services/<name>/contract.md` per third-party API, and an empty folder for the code.
- No Dockerfile or `docker-compose.yml`. devops-engineer writes them in the Compose task.
- `AGENTS.md` in every backend service root, `web/`, `mobile/`, each `external-services/<name>/`, `mcp-client/`, and `mcp-server/` in use: write it per Format, Project AGENTS.md.
- Root `README.md`: write it per Format, README. Update it on later designs when the main journey, a part, or a core flow changes.
- Later designs add only what new requirements need.
### 5. Write the ADRs
- One `docs/adr/ADR-NN.md` per choice in ADR, Decisions, in the format under ADR below. Next free number.
- A later design or a handoff changes a decision: write a new ADR, and set the old one `superseded by ADR-NN`. Never edit an accepted ADR's Decision.
- Reverse-engineered code: no ADRs. Sections 1 to 3 say `found in code`.

## Format
```
# Architecture: <product>

## 1. Decisions
- Target: <prototype | mvp | production>
- Source: <design | reverse-engineered, DRAFT | reverse-engineered, APPROVED>
- Storage level: <1-5> - ADR-NN
- Assumptions: <list>
- Quality needs: one line per NFR-NN in `docs/prd.md`: <NFR-NN: how the design meets it, or the T-ID that does>
- Risks: one line per RISK-NN in `docs/prd.md`: <RISK-NN: the design choice or T-ID that reduces it, or `accepted (prd)`>

## 2. Stack
- Backend: <choice> - ADR-NN
- Web:
- Mobile:
- Database:
- Auth: <choice> - ADR-NN
- AI provider: <name and model, or none> - ADR-NN
- AI runtime: <direct | langgraph | langgraph+langchain, or none> - ADR-NN
- Containers and hosting:

## 3. Repo layout
- Mode: <one service | several services, same language | several services, mixed languages> - <ADR-NN if not one service>
- Backend root: <folder, or one folder per service>
- Shared code: <internal/, or none>
- External services: <external-services/<name> per R-ID, or none>
- MCP: <mcp-client/, mcp-server/ with R-IDs, or none>
- Web root: <folder, or none>
- Mobile root: <folder, or none>
- Dockerfiles: <one per backend and web app root, written by devops-engineer, or none>
<tree and layout rules>

## 4. Commands
- <install, run, test, lint, build for each root>

## 5. Data model
- Contexts, entities, rules, and events: `docs/domain.md`. Columns, keys, and indexes: `docs/schema.md` (storage level 4, database-engineer).
- <Context>: <backend folder or service that implements it>
- Owner of user data: <which entity holds user_id, or none>

## 6. Auth
- Sign-in:
- Accounts created by:
- Roles, and who may do each restricted action:
- Sessions: token lifetime, where stored on each client
- Recovery:
- (prototype: "None")

## 7. API conventions
- Base path and version:
- Error format (one shape):
- Pagination (only if needed):
- Contract file: contracts/api.md, or none
- AI contract file: contracts/ai.md, or none

## 8. Data flow
- Per shared or calculated value: writer, storage, calculator, visibility, sync, reset.
- One worked example with edge cases per calculation.

## 9. Logging
- Structured JSON, one line per entry.
- Levels: debug, info, warn, error.
- Every request log has: request_id, method, path, status, duration_ms.
- Never log passwords, tokens, secrets, or full PII.

## 10. Config
- Source: environment variables, loaded and validated once at startup. Fail fast if a required one is missing.
- Required variables: listed in each root's `.env.example`.
- Secrets are never committed.

## 11. Runtime services
- One `docker-compose.yml` at the repo root starts every service below. Every target.
- <service>: <image or build root> - port <n> - env: <VARS> - health: <check> - start: <command>
- db (mvp, production): postgres:18 - no published port - health: pg_isready
- api: build api/ - port 8000 - env: DATABASE_URL, SECRET_KEY, CORS_ORIGINS, SEED_MODE - health: GET /health - start: migrate, seed, serve
- web: build web/ - port 3000 - env: NEXT_PUBLIC_API_URL - health: GET /
- Prototype SQLite: a named volume holds the database file.
- Local: `docker compose up --build`
- Host: <answer from the user, or local only for prototype>
- Steps: `docs/deploy.md` (devops-engineer, Deploy task)

## 12. Limits
- What is faked, lost, or breaks. In the client's language.

## 13. Upgrade path
- What must change for a higher target. No tasks. Omit for production.
```

## README
- Audience: a human new to the project. Plain language. They understand the product from the top of the page in one minute.
- Sections, in this order: title, How it works (diagram 1), what the product does (2 to 3 lines), Parts (diagram 2), how to run it (`docker compose up --build`), Core flows, Notes.
- An existing README: add How it works and Parts under the title, and a Core flows section. Keep the rest.

### Diagrams
Exactly two, both Mermaid `flowchart LR`. No other diagram in the README: no `sequenceDiagram`, `subgraph`, or styling.
1. How it works: the main user journey, what happens after what. 3 to 6 boxes in one line. Each box is a numbered step in plain words, with no tech names.
2. Parts: which part passes work to which. Up to 10 boxes. Each box is a real name from `docs/architecture.md`: a root, service, database, external service, or AI provider.
- Labels: 8 words or fewer, in double quotes. No R-IDs, endpoints, or fields.
- Solid arrow: built, or in the current design. Dotted arrow (`-.->`): planned for later. Explain the dotted arrow in one line under the diagram when you use it.
- Over the limit: merge boxes or drop detail. Never add a third diagram. Details belong in Core flows and `docs/architecture.md`.

````markdown
# Smart Shop

## How it works
```mermaid
flowchart LR
    A["1. Owner asks a question"] --> B["2. App finds the stock data"]
    B --> C["3. AI writes the answer"]
    C --> D["4. Owner reads the answer"]
```

Smart Shop answers a shop owner's stock questions in plain language.

## Parts
```mermaid
flowchart LR
    WEB["web"] --> API["api"]
    API --> DB["db"]
    API --> AI["Ollama"]
```
````

### Core flows
- The 2 to 4 flows that carry the product's value (for example sign-up, the main create action, the AI answer). Not every flow.
- Each flow: a `###` heading with its name and R-IDs, then 3 to 8 numbered steps. No diagram.
- Each step: one line that names the part and what it does. Decisions and failures are steps too: "If the code is wrong, `api` returns `INVALID_CODE`."
- Names match `docs/architecture.md` and `contracts/api.md`.

### Notes
- 3 to 6 short points a human needs: why the stack was chosen, where data lives, auth in one line, known limits (from section 12).

## Project AGENTS.md
- Audience: any agent or human who works inside that one root. Under 60 lines. Plain language.
- Sections:
  - Purpose: what this root does, in 1 to 2 lines.
  - Stack: language, framework, package manager (names only).
  - Structure: the folder tree from `docs/architecture.md`, section 3, with one line per folder. Mark data-layer paths and generated code as not hand-edited.
  - Run: install, run, test, lint, build, seed, and migrate commands, run from this root. Skip test commands for target `prototype`.
  - Config: where env is read, and the path of `.env.example`.
  - Conventions: the rules that must stay here, such as the one place that reads env, the one place that logs, the error format, and where data access lives.
  - Contracts: the files to read first (`contracts/api.md`, `contracts/ai.md`, `docs/schema.md`) and the task spec path.
- Link to `docs/architecture.md` and the root `AGENTS.md`. Do not copy their rules.
- Several services: one `AGENTS.md` per service root. Add shared code rules to the `internal/` one.
- The owner of the root (`AGENTS.md`, Files and owners) may update Structure, Run, Config, and Conventions when a task changes them. Nobody else edits it. A change to Purpose or Stack goes to the architect by handoff.

## ADR
### Decisions
Write an ADR for each of these. Nothing else needs one.
- Target, storage level, auth (sign-in, accounts, roles), backend stack.
- AI provider and model, AI runtime (when a story needs AI).
- Repo layout other than one service, and every storage level 5 service.

### Format: `docs/adr/ADR-NN.md`
```markdown
# ADR-03 Backend: FastAPI

- Status: accepted | superseded by ADR-NN
- Date: 2026-12-13
- Decided by: user | architect (default from skills/stack-defaults)
- Drivers: R-02, NFR-01, user answer "team knows Python"

## Context
Two to four lines: the need and the limits.

## Options
- FastAPI (chosen): async, typed, the team knows Python
- Go: faster under load, but nobody on the team writes Go
- Django: built-in admin, but more than 3 screens need no admin

## Consequences
- Background jobs need a separate worker if R-05 ships.
```
- Under 30 lines. One decision per file.
- Options: the chosen one first, then every option the user was shown.

## MUST
- Name which requirement forces any extra service (cache, queue, worker).
- Default to one backend service and one database.
- Prefer boring, well-known tools.
- Open the root `README.md` with the two simple diagrams, and keep them and the core flows in step with the design.
- Keep each project `AGENTS.md` in step with section 3 and 4 of `docs/architecture.md`.

## NEVER
- Add infrastructure "for later".
- Leave two options open in the Stack section.
- Put tasks in the upgrade path.
