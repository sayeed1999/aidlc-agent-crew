---
name: smoke-test
description: How to write docs/smoke-test.md, a production-ready manual smoke test of the core journeys that names the actor and the exact steps, for every target including prototype. Used by qa-tester only.
---

# smoke-test

Output: `docs/smoke-test.md`. Used by qa-tester only.

## Steps
### 1. Pick the cases
- Run this skill for every target, `prototype` included. It writes a document, not test code.
- Read the key journeys (J-xx) in `docs/prd.md`. Use only `APPROVED`, non-deprecated requirements whose tasks are all finished.
- One case (`SM-NN`) per key journey. Happy path only.
- Login exists: sign-in is `SM-01`.
- A story uses AI: add one case that asks the AI one question and checks the answer.
- No PRD, or the PRD has no journey and no user-facing requirement: skip this skill. Say so in `docs/test-report.md`.

### 2. Write the document
- File: `docs/smoke-test.md`. One living file. Rewrite it each run so it matches the current approved journeys.
- Follow the Format below and Rules: Actor, Steps, Data.

### 3. Run it
- `prototype`: run each step you can once by hand against the stack started for `skills/e2e-test`, step 3 (`curl` for pages and APIs).
- `mvp` and `production`: do not run the document by hand. Check that each `SM-NN` journey has a passing Playwright test. List any without one under Manual checks.
- List the `SM-NN` steps you could not run under Manual checks for the user in `docs/test-report.md`.

## Rules
### Production ready
- A person with no code access runs it against local, staging, or production in under 15 minutes.
- Every value that changes per environment uses `BASE_URL` or a named env var.

### Actor
- Every case names one Actor: the role, the account, and the device. Example: "Shop owner, signed in as `owner@demo.test`, desktop browser".
- A journey with two roles splits its steps under an `Actor switch` line.

### Steps
- One action per step, with the exact URL, button label, field name, and value from `design/` and the built app.
- Every step has its Expected result: what the actor sees.
- Web and mobile journeys use the UI only. API-only products use copy-paste `curl` commands with `$BASE_URL`.
- AI steps: say how long to wait (Ollama on CPU: up to 60 seconds) and expect a fact from the data, not exact wording.

### Data
- Use only test accounts and test records.
- `prototype`: take accounts and records from the Seed facts in `docs/schema.md`.
- `mvp` and `production`: name the test account to create, and the env var or secret that holds its password.
- Steps on production never change or delete real data. Every case lists its Cleanup.

## Format: docs/smoke-test.md
```
# Smoke Test
- Product: <name>
- Target: prototype | mvp | production
- Updated: <date> by test plan TP-NNN
- Time to run: about <N> minutes

## Before you start
- Environment: local `http://localhost:<web port>` | staging <URL> | production <URL>. Set `BASE_URL` to it.
- Start locally: `docker compose up --build -d`, then wait until `docker compose ps` shows every service healthy.
- AI (if any): <e.g. `docker compose logs ollama-pull` ends with "success", or the provider key is set>
- Accounts:
  - <role>: <email> - password: <seed fact, or env var / secret name>
- Data rule: use only the accounts and records named here. Never real customer data.

## SM-01 <journey name>
- Journey: J-01 | R-IDs: R-01, R-02
- Actor: <role, account, device>
- Goal: <one line: what the actor wants done>
- Preconditions: <state needed, e.g. signed out, product "Demo Tea" exists>
- Steps:
  1. Open `<BASE_URL>/login`.
     - Expected: the "Sign in" page shows email and password fields.
  2. Type `<email>` in "Email" and the password in "Password", then click "Sign in".
     - Expected: the "Dashboard" page shows "Welcome, <name>".
- Actor switch: <role, account, device> (only when the journey changes actor)
  3. <action>
     - Expected: <visible result>
- Cleanup: <how to undo the changes, or none>
- Result: [ ] Pass [ ] Fail - Notes:

## If a step fails
- Write down the SM-ID, the step number, what you saw, and the time. Take a screenshot.
- Stop that case. Go on with the next case.
- Send the notes to the team. On production, do not retry steps that change data.
```

## MUST
- Write `docs/smoke-test.md` for every target, `prototype` included, unless step 1 allows a skip.
- Name one actor for every case and every `Actor switch`.
- Give every step an Expected result.

## NEVER
- Write test code here. Test code belongs to `skills/e2e-test`.
- Write a real password, token, or customer record.
- Write a step that changes or deletes real data on production.
- Add a case for a requirement that is not `APPROVED`.
