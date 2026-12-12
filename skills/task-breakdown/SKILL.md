---
name: task-breakdown
description: Format and rules for the task index docs/tasks.md and one spec per task in docs/tasks/T-NN.md. Each spec states the exact technical work for one owner. Used by the architect only.
---

# task-breakdown

Output: `docs/tasks.md` (index and status) and `docs/tasks/T-NN.md` (one spec per task). Used by the architect.

## Files
```
docs/
  tasks.md        # index: one line per task, the only place for Status
  tasks/          # create if missing
    T-01.md       # one spec per task, never holds Status
    T-02.md
```

## Steps
### 1. List the approved requirements
- Only status `APPROVED`. Skip `[DEPRECATED]`.
- Skip R-IDs already covered by a task, unless the requirement changed.

### 1b. Group the stories into Bolts
A Unit is a context in `docs/domain.md`. A Bolt is a slice of one Unit that is built, then tested by qa-tester, before the next Bolt starts.
- One Bolt: 1 to 3 stories of one Unit that a user can try together.
- Order: the stories of the first key journey first, `MUST` before `SHOULD`. A Bolt depends only on earlier Bolts.
- 3 or fewer stories in this design: one Bolt.
- B1 also holds every Foundation task and Compose. The last Bolt also holds Deploy.
- Later designs continue the numbering. A finished Bolt gets new tasks only from the user's manual test of it.
- A Bolt is finished when every task in it is `done`.

### 2. Create tasks in this order
T-IDs follow the Bolt order, and this order inside each Bolt. The orchestrator runs the lowest ready T-ID of the current Bolt, so the order is the run order.
- 1. Database (storage level 4 only): `Foundation + schema and seed`. Owner `database-engineer`. Depends on `-`.
- 2. Backend: `Foundation + core`. Depends on the database foundation task, or `-` without one.
- 3. AI (only if `contracts/ai.md` exists): `Foundation + AI client`. Depends on the backend foundation task.
- 4. Frontend, one per root (`web`, `mobile`): `Foundation + <root>`. Depends on `-`.
- 5. Compose (every target): `Compose`. Owner `devops-engineer`. Depends on every foundation task.
- Items 1 to 5 go in B1.
- 6. Feature tasks of each Bolt: database, backend, AI, and frontend, grouped by R-ID.
- 7. Deploy (target `mvp` or `production`), in the last Bolt: `Deploy`. Owner `devops-engineer`. Depends on every other task.
- Skip a Foundation task whose root already has working code, and Compose when `docker-compose.yml` exists.
- Existing database and no `docs/schema.md`: replace item 1 with `Schema baseline`. Owner `database-engineer`. It writes `docs/schema.md` from the existing models and migrations and changes no table.

### 3. Split feature work by owner
- New tables or columns: one database-engineer task. Every backend or AI task that reads them depends on it.
- Feature with UI and API: one backend task and one frontend task. Neither depends on the other. Both follow the contract.
- AI feature: one ai-engineer task for tools, retriever, prompts, and the exported callable. It depends on the backend foundation task.
- Backend endpoint that calls AI: one backend-engineer task. It depends on the ai-engineer task that exports the callable.
- Requirement with no API: frontend task only. Requirement with no UI: backend task only.
- Web and mobile are separate frontend tasks.
- Set every task's Lane (Lanes below). A task that writes in two lanes: split it.
- Depends on lists only tasks whose output this task uses. The lane already orders tasks that share files.

### 4. Size every task
- One owner, one session.
- Backend: one feature folder, at most 5 endpoints.
- Frontend: one route group, at most 3 screens.
- Database: at most 5 tables.
- At most 12 Acceptance lines. Split the task if there are more.

### 4b. Set the Plan flag
The owner writes a plan and waits for the user's approval before a `required` task (`skills/flow`, step 5).
- Target `prototype`: `skip` for every task.
- Otherwise `required` for every Foundation task, every ai-engineer task, and every task with more than 6 Acceptance lines.
- Otherwise `skip`.

### 5. Write each spec
- Use the Spec format below.
- Reference contract entries, domain contexts and rules, tables, and screens by exact name. Do not copy them.
- Write Acceptance as checks a test can run: input, then exact output.
- Resolve every open question before writing the spec. A spec has no open questions.

### 6. Write the index
- One header per Bolt, then one line per task, in the Index format. Status `todo`.

### 7. Check coverage
- Every approved requirement is in at least one task.
- Every endpoint in `contracts/api.md` is in exactly one backend task.
- Every tool in `contracts/ai.md` is in exactly one ai-engineer task.
- Every screen in `design/` is in exactly one frontend task.
- Storage level 4: every entity in `docs/domain.md` is in exactly one database-engineer task.
- Every task has a Lane, and every path under Build lies inside it.
- Every spec has a Plan line set per step 4b.
- Every task is under exactly one Bolt header, and every R-ID of the design is in exactly one Bolt.

## Lanes
A lane is a set of files. Tasks in the same lane may touch the same files, so they run one at a time. Tasks in different lanes run in parallel.
- `backend`: every backend service root, `internal/`, the data layer, `ai/`, `external-services/`, `mcp-client/`, `mcp-server/`, their manifests, and the lock files. Tasks of database-engineer, backend-engineer, and ai-engineer.
- `web`: `web/`. Tasks of frontend-engineer.
- `mobile`: `mobile/`. Tasks of frontend-engineer.
- `infra`: `docker-compose.yml`, root `.env.example`, `Caddyfile`, `docs/deploy.md`, and the first `Dockerfile` in every root. Tasks of devops-engineer.
- Every lane: the task's own plan, `docs/plans/T-NN.md`.

### Running lanes
These rules hold for anyone who starts agents in parallel: the orchestrator, or the architect in Build mode.
- Run only tasks of the current Bolt: the first Bolt in `docs/tasks.md` that is not finished. The next Bolt starts after qa-tester passes this one and the user accepts it (Manual test below).
- A handoff runs whatever Bolt its task is in.
- A `docs/tasks.md` with no Bolt headers is one Bolt.
- At most one task per lane at a time. Tasks in different lanes start together.
- An `infra` task, or a task with no Lane, runs alone. Start it only when no other agent is running, and start nothing beside it.
- At most 4 agents at once.
- A client that cannot run agents in parallel runs one task at a time.

### Manual test
After qa-tester passes a Bolt, and before any task of the next Bolt or ship-check, the user tries it by hand.
- Tell the user: "B<n> <Unit> passed QA. Please test it by hand: start it with `docker compose up --build`, then follow the cases in `docs/smoke-test.md`."
- Ask with three options: `go ahead` (recommended), `problem: <what you saw>`, `stop`.
- `go ahead`: the Bolt is accepted. The next Bolt may start.
- `problem`: run architect with `change <what you saw> in B<n>`. The architect in Build mode switches to its own Change mode instead. Its fix tasks go into B<n>, which then runs, passes QA, and comes back to this test.
- `stop`: start nothing. The question comes back in the next session.

## Format: index `docs/tasks.md`
```
# Tasks
## B1 Catalog: manage products | R-IDs: R-01
- T-01 Foundation + schema and seed | database-engineer | Lane: backend | Depends on: - | todo
- T-02 Foundation + core | backend-engineer | Lane: backend | Depends on: T-01 | todo
- T-03 Foundation + web | frontend-engineer | Lane: web | Depends on: - | todo
- T-04 Compose | devops-engineer | Lane: infra | Depends on: T-01, T-02, T-03 | todo
- T-05 Products API | backend-engineer | Lane: backend | Depends on: T-02 | todo
- T-06 Products screens (web) | frontend-engineer | Lane: web | Depends on: T-03 | todo

## B2 Stock: record stock changes | R-IDs: R-02
- T-07 Stock changes API | backend-engineer | Lane: backend | Depends on: T-05 | todo
- T-08 Stock screens (web) | frontend-engineer | Lane: web | Depends on: T-06 | todo
- T-09 Deploy | devops-engineer | Lane: infra | Depends on: T-01, T-02, T-03, T-04, T-05, T-06, T-07, T-08 | todo
```
- Header: `## B<n> <Unit>: <what the user can do> | R-IDs: <R-IDs, or -  for a refactor>`.
- T-01 and T-03 run in parallel. T-05 and T-06 run in parallel. B2 starts after B1 passes QA.
- Status is the last field. Agents edit only that field of their own line.

## Format: spec `docs/tasks/T-NN.md`
```
# T-05 Products API

- Owner: backend-engineer
- R-IDs: R-01
- Lane: backend
- Depends on: T-02
- Stage: MVP
- Plan: skip

## Goal
Owners can list, add, rename, reprice, and delete products through the API.

## Read
- contracts/api.md: GET /v1/products, POST /v1/products, PATCH /v1/products/{id}, DELETE /v1/products/{id}
- docs/schema.md: products
- docs/architecture.md: section 6 (owner-only writes)
- docs/stories/R-01.md

## Build
- api/products/: router.py, service.py, schemas.py
- Register the router in api/main.py
- Name uniqueness is case-insensitive. Rely on the products_name_lower_key index and map its violation to 409 PRODUCT_NAME_TAKEN.
- Staff role on any write: 403 FORBIDDEN.

## Out of scope
- Stock changes (T-08)

## Acceptance
- POST /v1/products {"name":"Rice 5kg","price_cents":45000} as owner -> 201 with id
- POST /v1/products with an existing name in another case -> 409 PRODUCT_NAME_TAKEN
- POST /v1/products {"price_cents":-1} -> 400 VALIDATION_ERROR
- POST /v1/products as staff -> 403 FORBIDDEN
- Lint and test commands in docs/architecture.md section 4 pass
```

### Spec sections
- Read: the exact contract entries, tables, screens, and sections the owner needs. Nothing else.
- Build: the files or folders to create or change, and every technical rule not already in a contract.
- Out of scope: work a reader may assume belongs here, with the T-ID that owns it.
- Acceptance: runnable checks. The last line is always the lint and test commands (`prototype`: lint only). `prototype`: ask for no test files.
- devops-engineer specs: list the services, ports, env vars, and healthchecks from `docs/architecture.md` section 11 under Read.
- database-engineer specs: list the entities and their R-IDs, the seed mode, and the contract fields each table must serve.

## Status
- Status lives only in `docs/tasks.md`. The spec never holds it.
- `todo`: set by the architect.
- `in-progress`: set by the owner when starting, or when reopening to fix a handoff.
- `blocked`: set by the owner. Add `[H-NNN]` after the title.
- `built`: set by the owner when Acceptance passes.
- `done`: set by qa-tester after the checks for its R-IDs pass.

## MUST
- IDs are `T-` and two digits. Never renumber or reuse.
- Each task has exactly one Owner: database-engineer, backend-engineer, frontend-engineer, ai-engineer, or devops-engineer.
- Append new tasks for later requirements. Add `Update Compose` only when services, ports, or env vars change.

## NEVER
- Reopen a `done` task for a new requirement. Create a new task.
- Write a spec with an open question, "as needed", or "appropriate".
- Assign a task to the architect, product-owner, ui-ux-designer, or qa-tester.
- Put two owners' work in one task.
