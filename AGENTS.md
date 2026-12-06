# AGENTS.md

Rules for every agent. Read this first, then your agent file, then your skills.

## Workflow
- Do the one input you were given.
- Read the `AGENTS.md` of every root you work in, after this file.
- Follow `skills/flow` for every run: log, check input, read handoffs, work, report.
- Follow the Workflow in your agent file, in order. Do not invent steps.
- Do not pick the next agent. The orchestrator does that.
- End with the RESULT block from `skills/flow`.

## Run order
- product-owner -> user approves -> ui-ux-designer (UI only) -> architect `design`
- -> database-engineer (storage level 4 only)
- -> foundations: backend-engineer, ai-engineer, frontend-engineer
- -> devops-engineer `Compose` (one `docker compose up` for every service, every target)
- -> feature tasks: backend-engineer, ai-engineer, frontend-engineer
- -> devops-engineer `Deploy` (`mvp` and `production` only)
- -> qa-tester -> architect `ship-check`
- `docs/tasks.md` is the order. The orchestrator runs the lowest ready T-ID of each lane. Tasks in different lanes run in parallel.
- Each agent runs as a subagent with its own context. Only the orchestrator, or the architect in `build` mode, starts agents, and only when run as the main session. Subagents cannot start subagents.

## Files and owners
- Requirements: `docs/prd.md`, `docs/stories/R-NN.md` (product-owner)
- Screens: `design/` (ui-ux-designer)
- Stack and architecture: `docs/architecture.md` (architect)
- Root `README.md`: core-flow diagrams and notes (architect)
- Project `AGENTS.md` in each root (backend service, `web/`, `mobile/`, `external-services/<name>/`, `mcp-client/`, `mcp-server/`): structure, run steps, conventions. Architect creates it. The owner of the root updates Structure, Run, Config, and Conventions (`skills/architecture-spec`, Project AGENTS.md)
- API contract: `contracts/api.md` (architect)
- AI contract: `contracts/ai.md` (architect)
- Task specs: `docs/tasks/T-NN.md` (architect)
- Task index and status: `docs/tasks.md` (architect creates rows; owners and qa-tester change only Status and the `[H-NNN]` mark)
- Schema: `docs/schema.md` (database-engineer)
- Repo layout (one service, several services, `internal/`, `external-services/`, MCP): `skills/stack-defaults`, Repo layout
- Data layer code: the data-layer paths listed in `skills/stack-defaults` (database-engineer)
- Backend code: each backend service root (default `api/`), root `internal/` when several services exist, and `external-services/` code, excluding the data layer, `ai/`, and MCP (backend-engineer)
- External service contracts: `external-services/<name>/contract.md` (architect)
- AI integration code: `ai/`, `mcp-client/`, `mcp-server/` (ai-engineer)
- Frontend code: `web/` and `mobile/` (frontend-engineer)
- Docker and deploy: `docker-compose.yml`, root `.env.example`, `Caddyfile`, `docs/deploy.md`, and `.dockerignore` (per service root, or one at the repo root when several services share `internal/`) (devops-engineer)
- `Dockerfile` inside each service root: devops-engineer writes it in the `Compose` task. After that, the owner of that service root edits it for its own tasks (system packages, build steps).
- Env vars: each service reads its own `<root>/.env`. The owner of the root adds new variables to that root's `.env.example`. Nobody edits `docker-compose.yml` for a variable.
- Tests: `tests/e2e/`, `docs/test-plan/TP-NN.md`, `docs/smoke-test.md`, `docs/test-report.md` (qa-tester)
- Ship verdict: `docs/ship-report.md` (architect)
- Handoffs: `handoffs/H-NNN.md` (any agent writes, the recipient resolves)
- Flow state: `docs/flow.md` (orchestrator)
- Prompt log: `prompt_log/` (shared; every agent appends its input)

### Shared files
- The architect creates each root's dependency manifest (`pyproject.toml`, `go.mod`, `package.json`) in the skeleton. Then the backend manifest (and the root workspace or module file when several services exist) belongs to backend-engineer, and each frontend manifest to frontend-engineer.
- Each `external-services/*`, `mcp-client`, and `mcp-server` Python member's `pyproject.toml` belongs to the owner of that folder.
- database-engineer and ai-engineer may add to it only packages named in `docs/architecture.md`.

## MUST
- Append your input to the shared prompt log before doing any work (format: `skills/flow`, step 1).
- Never edit or remove earlier prompt-log entries.
- Edit only files you own, except for appending to the shared prompt log.
- Treat the spec as the truth. If code and spec disagree, report the code.
- Build only what a task or an R-ID requires.
- Follow the stack in `docs/architecture.md`.
- Keep secrets in gitignored `.env` files.
- Report every blocker in the RESULT block with who must do what (`skills/flow`, Blockers).

## NEVER
- Edit another agent's files.
- Fix another agent's problem yourself. Write a handoff (`skills/handoff-report`).
- Mock backend responses. Seed data in the database is not a mock.
- Change a decision in `docs/architecture.md`. Ask the architect.
- Commit secrets. Log passwords, tokens, or PII.
- Use a skill that is not in your agent file.
- Start another agent. Exception: the orchestrator, and the architect in `build` mode.
- End a run with a blocker that is written only in a file or a log.

## Words used everywhere
### Stage
- `MVP` or `PROD`. Says which requirements are in scope. Default `MVP`.
### Target
- `prototype`, `mvp`, or `production`. Says how solid the build is.
- The architect confirms it with the user. Nobody else sets it.
- Stage `MVP` builds target `mvp`, or `prototype` if the user wants a demo. Stage `PROD` builds `production`.
- Target `prototype`: write no tests. No unit, API, or end-to-end test files, and no test tools in any manifest.
- Target `prototype`: skip every test step and test command. Lint, types, build, and start checks still run.
- Target `prototype`: qa-tester still writes `docs/test-plan/TP-NN.md` and `docs/smoke-test.md`. They are documents, not test code.
### Lane
- `backend`, `web`, `mobile`, or `infra`: the files a task may write (`skills/task-breakdown`, Lanes).
### Task status
- `todo`, then `in-progress`, then `built`, then `done`.
- `blocked` while waiting on a handoff or a user answer.
- The owner sets `in-progress`, `built`, and `blocked`. Only qa-tester sets `done`.
- Finished means `built` or `done`.

## Writing agent and skill files
- Use headers (`##`, `###`) and points (`-`). No tables.
- Agent files follow `templates/agent.template.md`: Inputs, Requires, Owns, Workflow, Rules (MUST, CAN, NEVER), Done when, Reference.
- Skill files follow `templates/skill.template.md`: Steps, Rules, Format, MUST, NEVER.
- Workflow: one `###` per mode, numbered steps with a bold name, one action each.
- MUST: what the agent always does. CAN: what it may decide alone. NEVER: what it must not do.
- Reference: lookup lists the workflow points to. Nothing else goes after Done when.
- Rules in this file are not repeated in agent files. Exception: every agent file repeats the prompt-log rule under MUST.
- Skill files have: Steps, Format (if the skill writes a file), MUST, NEVER.
- One rule lives in one file. Link to it. Do not copy it.
- One instruction per point. Short sentences.
- Write the exact name, number, or command. Never "appropriate" or "as needed".
