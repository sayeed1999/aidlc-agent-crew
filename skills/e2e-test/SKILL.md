---
name: e2e-test
description: How to pick end-to-end journeys, write minimal Playwright tests, run them against the docker compose stack, and report results. Used by qa-tester only.
---

# e2e-test

## Steps
### 1. Choose the tests
- Take the key journeys (J-xx) from `docs/prd.md`. Test only `APPROVED`, non-deprecated requirements whose tasks are all finished. A journey with an unfinished step waits for a later Bolt.
- One happy-path test per journey.
- One happy-path check for each `MUST` or `SHOULD` requirement that no journey covers.
- A `Fix:` or `Refactor:` task: one check per Acceptance line a user can see, and one happy-path check per README core flow it touches.
- Targets `prototype` and `mvp`: at most 1 negative or edge case per journey. 0 is fine. Prefer 0 unless the journey is critical (login, payment).
- Targets `prototype` and `mvp`: about 15 checks at most.
- Target `production`: at most 1 or 2 negative cases per critical journey. Also check every acceptance criterion of the `PROD` requirements. No fixed cap.
- Write the plan before any test or check. See step 1b.

### 1b. Write the test plan
- Run this step for every target, before step 2 and before any manual check.
- File: `docs/test-plan/TP-NN.md`. One per run. `NN` is the next free number, starting at `001`.
- Never edit an `APPROVED` plan. A later run writes a new one.
- Cover every task in scope for this run, and every load check from step 2b.
- Step 2 and step 3 run only what the plan lists.
- Targets `mvp` and `production`: write it `DRAFT` and get the user's approval before step 2. Ask and apply the answer as `skills/flow`, step 5 says (`approve plan` or `change plan: <what>`). Target `prototype`: write it `APPROVED`.

### 2. Write the tests
- Target `prototype`: write no test files (`AGENTS.md`, Target). Skip this step.
- Folder: `tests/e2e/`. Tool: Playwright (`@playwright/test`), for web and for API tests (its `request` fixture). The architecture may name another tool.
- Filename: `j01-<name>.spec.ts`, or `r05-<name>.spec.ts` for a requirement outside any journey.
- Header comment in each file: `R-IDs: R-01, R-02` and `Journey: J-01` (or `-`).
- Steps are user actions, then checks on visible results. API-only: requests, then checks on responses.
- Use the real running app. No mocks.
- AI journeys with Ollama as the provider: set the test timeout to 180 seconds. A local model on CPU answers in 10 to 60 seconds.
- AI answers vary. Check the shape and the tool result (a product name from the seed, a number), not exact wording.
- Fresh test data per run (unique emails). Clean up if it is easy.
- Prototype: read facts from the Seed facts in `docs/schema.md`. Never assume seed rows that are not listed there.
- Mobile screens: Playwright cannot run them. Write a short manual checklist in the report for the user. Test the mobile flows' API calls instead.

### 2b. Write the load tests (target `production` only)
- One check per `NFR-NN` in `docs/prd.md` with a number for speed or scale. None: skip this step.
- File: `tests/load/nfr-NN.js`, a k6 script. Users: the scale number. Threshold: the speed number as p95. Duration: 1 minute.
- Hit the endpoints of the journey the NFR names, as a signed-in user when the journey needs one. Read the base URL from `__ENV.BASE_URL`.
- Run it in step 3, after the end-to-end tests: `docker run --rm -i --add-host=host.docker.internal:host-gateway -e BASE_URL=http://host.docker.internal:<api port> grafana/k6 run - < tests/load/nfr-NN.js`.
- A missed threshold is a FAIL. Send it to backend-engineer, or to the architect when the design cannot meet it.

### 3. Run
- Start the stack: `docker compose up --build -d`. Wait until every service is healthy.
- `mvp` and `production`: run `pnpm exec playwright test` in `tests/e2e/`. Run all tests, including earlier ones.
- `prototype`: run each check chosen in step 1 once by hand against the running stack (`curl` for pages and APIs). Run the smoke test per `skills/smoke-test`, step 3. List what you could not check under Manual checks for the user.
- A failed test runs once more. Record both results. A pass on the second run counts as PASS and is marked `flaky`.
- Stop the stack: `docker compose down`.
- If the stack does not start, that is a FAIL. Send a handoff to devops-engineer.
- Docker not available: raise an `env` blocker (`skills/flow`). Never write a verdict for tests you did not run.

### 4. Report
- Write `docs/test-report.md` in the Format below.
- PASS: set the tested tasks to `done` in `docs/tasks.md`.
- FAIL: write one handoff per failure to the agent who must fix it (see `skills/handoff-report`). Leave failing tasks not `done`.

## Format: docs/test-plan/TP-NN.md
```
# Test Plan TP-NNN
- Target: prototype | mvp | production
- Stage: MVP | PROD
- Date: <date>
- Tasks in scope: T-01, T-02
- Status: DRAFT | APPROVED

## Checks
- C-01 | Journey: J-01 | R-IDs: R-01 | Happy path | <one line: user action and expected result>
- C-02 | Journey: J-01 | R-IDs: R-01 | Edge | <one line> | Why: <reason>, or `none`
- C-03 | NFR-02 | Load | <users> users for 1 minute, p95 under <time>
```

## Format: docs/test-report.md
```
# Test Report
- Test plan: TP-NNN
- Smoke test: docs/smoke-test.md (SM-01 to SM-NN) | skipped: <reason>
- Verdict: PASS | FAIL
- Stage: MVP | PROD
- Date: <date>
- Stack started with docker compose: yes | no

## Results
- <test or check name> | Journey: J-01 | R-IDs: R-01 | PASS | FAIL | flaky | <note>

## Failures
### F-01 <title>
- R-ID:
- Steps:
- Expected:
- Actual:
- Responsible: database-engineer | backend-engineer | ai-engineer | frontend-engineer | devops-engineer | ui-ux-designer | architect | product-owner

## Manual checks for the user
- <mobile or other things not run>
```

## MUST
- Write `docs/test-plan/TP-NN.md` before any test or check.
- Record when the stack did not start with compose.
- Note it in the report when you update a test because its requirement changed.

## NEVER
- Edit a test to force a pass.
- Delete or skip a failing test.
- Fix application code.
- Add a test or check that is not in the plan.
- Write edge-case matrices or visual tests. Load tests only per step 2b.
