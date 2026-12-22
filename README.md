# aidlc-agent-crew

Nine working agents, an orchestrator, and eighteen skills take an MVP from a one-line idea to a ship decision. This repo is the kit: role files, skill files, and shared rules. It does not contain a product.

```mermaid
flowchart TD
  subgraph L1["Layer 1: orchestrator"]
    orch["orchestrator"]
  end
  subgraph L2["Layer 2: agents"]
    po["product-owner"]
    ux["ui-ux-designer"]
    arch["architect"]
    db["database-engineer"]
    be["backend-engineer"]
    fe["frontend-engineer"]
    ai["ai-engineer"]
    dev["devops-engineer"]
    qa["qa-tester"]
  end
  subgraph L3["Layer 3: skills"]
    write_prd["write-prd"]
    wireframe_html["wireframe-html"]
    domain_model["domain-model"]
    stack_defaults["stack-defaults"]
    architecture_spec["architecture-spec"]
    api_contract["api-contract"]
    ai_contract["ai-contract"]
    task_breakdown["task-breakdown"]
    security_review["security-review"]
    db_schema["db-schema"]
    backend_impl["backend-impl"]
    frontend_impl["frontend-impl"]
    ai_impl["ai-impl"]
    docker_deploy["docker-deploy"]
    e2e_test["e2e-test"]
    smoke_test["smoke-test"]
  end
  orch --> po
  orch --> ux
  orch --> arch
  orch --> db
  orch --> be
  orch --> fe
  orch --> ai
  orch --> dev
  orch --> qa
  po -.-> write_prd
  ux -.-> wireframe_html
  arch -.-> domain_model
  arch -.-> stack_defaults
  arch -.-> architecture_spec
  arch -.-> api_contract
  arch -.-> ai_contract
  arch -.-> task_breakdown
  arch -.-> security_review
  db -.-> db_schema
  be -.-> backend_impl
  fe -.-> frontend_impl
  ai -.-> ai_impl
  dev -.-> docker_deploy
  qa -.-> e2e_test
  qa -.-> smoke_test
```

**Projects built with this crew:**

- [Smart Shop Assistant](https://sayeed1999.github.io/smart-shop-assistant/) | Stage: Prototype
- [MFS-Next: Next Generation MFS apps](https://sayeed1999.github.io/MFS-Next/) | Stage: Prototype

## Quick Start Guide

### Install or update
Needs `git` and `bash` (macOS/Linux terminal, or Git Bash/WSL on Windows). Run from any folder, and again to update:

```bash
curl -fsSL https://raw.githubusercontent.com/sayeed1999/aidlc-agent-crew/main/install.sh | bash
```

Installs the agents and skills for **Claude Code, Cursor, VS Code Copilot, OpenCode**, and other compatible agents.

### Start
Open your project, then call the first agent with your client meeting notes:
- **Claude Code:** open a `claude` terminal and run `@"product-owner (agent)" <path_to_meeting_notes>`
- **Cursor:** in Agent chat, run `/product-owner <path_to_meeting_notes>`
- **VS Code Copilot:** in Copilot Chat, run `@product-owner.agent.md <path_to_meeting_notes>`, or pick the agent from the agents dropdown
- **OpenCode:** open an `opencode` terminal and run `@product-owner <path_to_meeting_notes>`

### Run
Run the agents one by one, in this order. Stage defaults to `MVP`; add a Stage only for a `PROD` run.

```text
@product-owner <requirements_here>
@product-owner Input: approve R-01, R-02
@ui-ux-designer proceed
@architect proceed
@database-engineer Input: T-01
@backend-engineer Input: T-02
@ai-engineer Input: T-03
@frontend-engineer Input: T-04
@devops-engineer Input: T-05
@qa-tester Input: run
@architect Input: ship-check
```

Use the call form from Start for your tool. You approve requirements and run the real deploy. Shared rules: `AGENTS.md`.

#### Change an existing app
The orchestrator sorts each new request into `new`, `feature`, `defect`, `refactor`, or `incident`, writes the path to `docs/plans/intent-NN.md`, and asks you to approve it before any agent runs.

```text
@architect Input: reverse-engineer          # once, for code the crew did not build
@architect Input: reverse-engineer approve plan
@product-owner <new feature notes>          # feature: then the usual run
@architect Input: change checkout total ignores the discount   # defect or refactor
@architect Input: change checkout total ignores the discount approve plan
@devops-engineer Input: ops the site returns 502 since 10:00   # incident in a running app
@devops-engineer Input: ops the site returns 502 since 10:00 approve plan
```

- `reverse-engineer` reads the code and writes `docs/architecture.md` (what exists) and adds two simple diagrams and a Core flows section to `README.md` (how the parts work together). You check both before anything else runs. It never changes code.
- `change` finds the cause, plans `Fix:` or `Refactor:` tasks, and skips the product-owner. QA then checks the fix and the core flows it touches.
- `ops` reads the logs, matches a Runbook entry in `docs/deploy.md`, and shows you the fix commands (marked `deletes data` or `downtime` where they do). Nothing changes until you approve. A new kind of problem gets a new Runbook entry. Run it where the app runs.

#### Plan approvals
Before costly work, an agent writes a plan in `docs/plans/` and stops for your approval. This happens for the architect's design, and for every task whose spec says `Plan: required` (foundation tasks, AI tasks, and large tasks; never for `prototype`). Open the plan, then run the same agent again with your answer:

```text
@architect Input: design approve plan
@backend-engineer Input: T-02 approve plan
@backend-engineer Input: T-02 change plan: use one service file per entity
```

The orchestrator asks you these in the chat instead.

### Run it automatically, with parallel work (Claude Code)
```bash
claude --agent orchestrator
```

- It runs each agent as a subagent with its own context, and asks you before each batch.
- Tasks in different lanes (`backend`, `web`, `mobile`) run at the same time. Tasks in the same lane run one at a time.
- Without the orchestrator: start `claude --agent architect`, and after the design ask it to `build`. It runs the tasks with engineer subagents, in parallel by lane.

## Run order
```mermaid
flowchart LR
  po[product-owner] --> approve[you approve]
  approve --> ux[ui-ux-designer]
  ux --> ad[architect: design]
  ad --> db[database-engineer]
  db --> be[backend-engineer]
  db --> ai[ai-engineer]
  ad --> fe[frontend-engineer]
  be --> do[devops-engineer]
  ai --> do
  fe --> do
  do --> qa[qa-tester]
  qa --> as[architect: ship-check]
  as --> you[you deploy with docs/deploy.md]
```

- Skip `ui-ux-designer` when the product has no UI.
- Skip `database-engineer` when storage is below level 4 (no database).
- Skip `backend-engineer` when no requirement needs an API.
- Skip `ai-engineer` when no requirement needs AI or LLM features.
- `devops-engineer` writes `docker-compose.yml` for every target, so `docker compose up` always starts the whole app. It writes `docs/deploy.md` for `mvp` and `production` only.
- Work runs in Bolts: small slices of one business area (a Unit), 1 to 3 stories each. Every Bolt is built and tested by QA. Then the crew stops and asks you to test it by hand with `docs/smoke-test.md`. Reply `go ahead` to start the next Bolt, or `problem: <what you saw>` to get it fixed inside that Bolt first. Small products are one Bolt.
- The next task is the lowest T-ID of the current Bolt whose dependencies are finished.
- Any agent that cannot finish returns its blockers in the RESULT block: a question for you, or a handoff to another agent. The orchestrator asks you every question.
- On a QA `FAIL` or a ship `BLOCK`, run the agent named in the handoff, then QA again, then the ship check again.

## What each agent reads and writes
### product-owner
- Reads: your idea, or `approve R-NN, ...`
- Writes: `docs/prd.md` (goals with measures, quality needs, risks), `docs/stories/R-NN.md` (`DRAFT` until you approve)
### ui-ux-designer
- Reads: approved user stories
- Writes: `design/`
### architect (design)
- Reads: approved PRD, `design/index.html`
- Writes: `docs/domain.md` and `docs/plans/design-NN.md` (you approve both first), then `docs/adr/ADR-NN.md` (one per key decision), `docs/architecture.md`, `contracts/api.md`, `contracts/ai.md`, `docs/tasks.md` (index), `docs/tasks/T-NN.md` (one spec per task), the project skeleton, the product's `README.md` (two simple diagrams, core flows, notes)
### database-engineer
- Reads: its task spec, `docs/architecture.md`, `contracts/api.md`, `contracts/ai.md`
- Writes: `docs/schema.md`, models, migrations, seed (demo data for prototypes, reference data for mvp and production)
### backend-engineer
- Reads: its task spec, `docs/architecture.md`, `contracts/api.md`, `docs/schema.md`
- Writes: the backend root (`api/`), excluding the data layer and the `ai/` folder
### ai-engineer
- Reads: its task spec, `docs/architecture.md`, `contracts/ai.md`, `contracts/api.md`, `docs/schema.md`
- Writes: the `ai/` folder inside the backend root
### frontend-engineer
- Reads: its task spec, `docs/architecture.md`, the screen HTML files under `design/`, `contracts/api.md`
- Writes: `web/` or `mobile/`
### devops-engineer
- Reads: its task spec, `docs/architecture.md` section 11, each root's `.env.example`
- Writes: `docker-compose.yml`, first `Dockerfile`s, root `.env.example` (Compose task); `docs/deploy.md` (Deploy task)
### qa-tester
- Reads: PRD, finished tasks, `docs/schema.md` seed facts, the running app (started with `docker compose`)
- Writes: `docs/test-plan/TP-NN.md` (you approve it before tests run, `mvp` and `production`), `tests/load/` (`production`), `docs/smoke-test.md` (every target: actor, steps, expected result per core journey), `tests/e2e/`, `docs/test-report.md` (prototype: test plan, smoke test, and report only, no test files)
### architect (reverse-engineer)
- Reads: the existing code
- Writes: `docs/architecture.md` (`Source: reverse-engineered`), `docs/domain.md`, README diagrams and Core flows, `contracts/api.md` (existing endpoints), each root's `AGENTS.md`
### architect (change)
- Reads: `docs/architecture.md`, README Core flows, the code the request touches
- Writes: `docs/plans/change-NN.md` (you approve it first), `Fix:` or `Refactor:` tasks
### architect (ship-check)
- Reads: `docs/test-report.md`
- Writes: `docs/ship-report.md` (`SHIP` or `BLOCK`)

Any agent may also write `handoffs/H-NNN.md`. An engineer on a `Plan: required` task writes `docs/plans/T-NN.md` first.

## Is it enough for an MVP launch?
- Covered: requirements, screens, stack, contract, task specs, schema and seed data, backend, AI/LLM integration, frontend, Docker, end-to-end tests, security checklist, deploy steps.
- Done by you: approving requirements, running the real deploy, DNS and domain, setting production secrets on the host, a restore test of your first backup.
- Production only: load tests for each speed or scale need, a static security scan, and Monitoring and Runbook steps in `docs/deploy.md`. You set up the uptime service.
- Not covered: CI pipeline, analytics, legal pages. Add them as requirements when you need them.

## Example project
```
docs/
  prd.md                  product brief and requirement index
  stories/R-01.md         one file per requirement
  tasks.md                task index and status
  tasks/T-01.md           one technical spec per task
  plans/design-01.md      plans you approve before the work starts
  plans/T-02.md
  schema.md               tables, keys, indexes, seed facts
  domain.md               business contexts, entities, rules, events (no tech)
  architecture.md
  adr/ADR-01.md           one file per key decision: options, choice, why
  deploy.md
  smoke-test.md           manual smoke test of the core journeys, any environment
  test-report.md
  ship-report.md
  flow.md
design/
  index.html              gallery; each card opens one screen
  styles.css              screen frames and gallery previews; screen UI uses Tailwind CSS
  app/01-sign-in.html     one file per screen; Continue links to the next file
  app/02-home.html
contracts/api.md
contracts/ai.md
handoffs/H-001.md
tests/e2e/                Playwright tests
api/                      FastAPI (layout in skills/stack-defaults)
web/                      Next.js
mobile/                   Expo (only if the PRD lists android or ios)
docker-compose.yml
.env.example
prompt_log/               shared append-only daily logs
  YYYY_MM_DD.txt          [timestamp] [agent-name] [prompt]
```

## Where to change what
- Default stack, folders, commands: `skills/stack-defaults/SKILL.md`
- Who runs next: `agents/orchestrator.agent.md`, "Next step list"
- What one role may touch: its `agents/<role>.agent.md`, "Owns" and "NEVER"
- How one kind of file is written: its `skills/<name>/SKILL.md`, "Format"
- Rules for everyone: `AGENTS.md`
- Prompt log: `prompt_log/` (shared append-only daily logs; every agent records its input)
- Adding an agent: copy an agent file, add it to `AGENTS.md`, the orchestrator's tools, `skills/task-breakdown` owners, and `skills/handoff-report`.

## This repo
```
AGENTS.md                          rules every agent reads
agents/<role>.agent.md             one role: inputs, requires, owns, workflow, MUST, CAN, NEVER, done when
skills/<name>/SKILL.md             how that role does one kind of work
templates/                         the structure every agent and skill file follows
```
