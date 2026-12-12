---
name: flow
description: Shared rules for one agent run - input checks, decisions, blockers, handoffs, and the RESULT block. Used by every working agent.
---

# flow

The rules for one run. Who runs next is the orchestrator's job, not yours.

## Steps
### 1. Log the input
- Before anything else, append the complete prompt received for this run verbatim to `prompt_log/YYYY_MM_DD.txt`, using the date from the timestamp.
- Format each entry as `[<ISO-8601 timestamp with offset>] [<agent-name>] [prompt]`, followed by the verbatim message and a blank line.
- `<agent-name>` is the agent the prompt invokes, as in its `name` field (e.g. `architect`). Your own input: your name. A prompt you send to another agent: that agent's name.
- Log the prompt only. No system messages.
- Create the folder or daily file if missing. Never edit earlier entries.
- Other agents may append at the same moment. With Bash, append the whole entry in one write: `cat >> prompt_log/YYYY_MM_DD.txt <<'PROMPT_LOG_END'`. Without Bash, add it with one Edit at the end of the file.

### 2. Check the input
- `T-NN`: read `docs/tasks/T-NN.md` and its row in `docs/tasks.md`. You must be the Owner. Every task in Depends on must be finished. The task must be in the current Bolt (`skills/task-breakdown`, Running lanes). If not, change nothing and return `failed`. For the Bolt, Next is "finish B<n>: QA pass and the user's manual test".
- `H-NNN`: read `handoffs/H-NNN.md`. Fix only what it reports.
- Other inputs (`design`, `ship-check`, `run`, `approve R-NN`, notes): use them only if your agent file lists them.
- No Stage in the input: use `MVP`.

### 3. Check Requires
- Every file under Requires in your agent file must exist.
- If one is missing, create nothing. Return `failed` with a Blocker that names the file and the agent that writes it.
- Never invent a missing architecture, contract, schema, task spec, screen, or skeleton.

### 4. Read open handoffs
- Open files in `handoffs/` with `To: <you>` and `Status: open`.
- Handle them first if they block your input.

### 5. Plan
The user approves a plan before work that is costly to redo. Plan only when one of these holds:
- Your input is `T-NN` and its spec says `Plan: required`. Plan now, before step 6. File: `docs/plans/T-NN.md`.
- Your agent file's Workflow has a **Plan** step for this mode. Plan when the Workflow reaches it. File: the name that step gives.

How:
- No plan file, or Status `DRAFT`: write or update it per Format: Plan.
  - One step per action, in the order you will do them: a file to write or change, or a command to run.
  - A choice that your spec, contract, or CAN does not settle goes under Questions (see Decisions, Ask the user when).
  - Ask for approval: one Ask `Approve plan <path>?` (add `and <review file>` when your Plan step names one) with options `approve plan` (recommended) and `change plan: <what>`, plus every item under Questions.
  - Running as the main session with `AskUserQuestion`: ask there and wait. Otherwise return Outcome `question` and stop.
  - Before approval, write nothing but the plan file and any review file your Plan step names. Set your task `in-progress`.
- The input carries `approve plan`: write the answers under Decisions, set Status `APPROVED`, and continue.
- The input carries `change plan: <what>`: update the plan, keep `DRAFT`, add a line under Changed, and ask again.
- Status `APPROVED`: follow the steps in order. Tick each one `[x]` when it is done.
  - A step must change and the change is under Ask the user when: stop and ask.
  - Any other change: edit the step and add a line under Changed.
- The work is finished: set Status `DONE`.

### 6. Do the work
- Follow the Workflow in your agent file, in order.
- Set your task `in-progress` when you start.
- Follow Working beside other agents.

### 7. Decide, or raise a blocker
- Use Decisions and Blockers below.
- Finish every part of the work that is not blocked before you return.

### 8. Finish
- Set your task status: `built` when done, `blocked` when a blocker stops it.
- Stop every server and container you started.
- End with the RESULT block. It is your whole final message.

## Working beside other agents
Other agents may run at the same time in other lanes (`skills/task-breakdown`, Lanes). The `Lane:` line of your input names yours.
- Write only inside your lane. A file outside it must change: write a handoff.
- `docs/tasks.md`: change only your own line, with one Edit. Never rewrite the file. If the Edit fails because the file changed, read it again and retry.
- `handoffs/`: reserve the number as `skills/handoff-report` step 2 says.
- Run install, lint, format, test, and build commands from your own root.
- Never run `git checkout`, `git stash`, `git reset`, `git clean`, `docker compose down`, or a formatter on the whole repo.

## Decisions
A decision exists when two or more options are reasonable and the files do not settle it.

### Decide alone when
- Your agent file lists it under CAN.
- It is easy to change later: names, copy, spacing, file layout inside your own area.
- `skills/stack-defaults`, `docs/architecture.md`, or your task spec already answers it.

### Ask the user when
- It changes scope, API, data model, auth, or the stack.
- It is hard to undo.
- Stage is `PROD` and the files do not settle it.

### Always ask before
- Deleting data
- Deploying
- Spending money

## Blockers
A blocker is anything that stops you from finishing your input. Every blocker goes in the RESULT block. Never leave one only in a file or a log.

### Kinds
- `user`: a decision, an answer, a credential, or an approval only the user can give.
  - Outcome `question`. Write it under Asks.
- `agent`: another agent's file is wrong, missing, or contradicts the spec.
  - Write one handoff per problem (`skills/handoff-report`). Set your task `blocked` and add `[H-NNN]` to its title in `docs/tasks.md`.
  - Outcome `blocked`.
- `env`: the machine is missing something: Docker not running, a tool not installed, a port in use, no network.
  - Outcome `question`. Give the exact command the user runs to fix it.
  - Never mark the work `built` or PASS around it. Mark it `NOT VERIFIED` when your skill allows that.

### How to write one
- Name exactly what is missing: the file, field, endpoint, table, command, or decision.
- Name who must act: `user`, or the agent name.
- Name the exact action that unblocks you.
- For a question: 2 to 4 numbered options. The first is your recommendation. One-line trade-off each.
- Send all open blockers together in one RESULT. Never one per run.

## Format: RESULT block
```
RESULT
Agent: <name>
Input: <input>
Outcome: done | blocked | question | failed
Verdict: PASS | FAIL | SHIP | BLOCK | -
Summary: <1-2 lines>
Requirements: <R-IDs covered, or ->
Tasks: <T-NN -> status, or ->
Handoffs: <H-NNN -> agent, or ->
Resolved: <H-NNN, or ->
Asks:
- Q1 [user | env] <question> | 1. <option> (recommended) - <trade-off> | 2. <option> - <trade-off> | Blocks: <what stops until answered>
Next: <the one action that unblocks this run, e.g. "user answers Q1", "database-engineer resolves H-007", or ->
```
- `done`: the input is finished. `Asks` and `Next` are `-`.
- `blocked`: waiting on another agent's handoff. `Next` names the agent and the handoff.
- `question`: needs the user. The orchestrator asks each item under Asks, then runs you again with the answers.
- `failed`: wrong input or missing required file. `Next` names the agent that must write the file.
- The RESULT block is the only thing the orchestrator reads. No recap of edits, no code, no file contents, before or after it.
- A plan approval: `Q1 [user] Approve plan docs/plans/T-08.md? | 1. approve plan (recommended) - start the work | 2. change plan: <what> - I revise the plan and ask again | Blocks: T-08`.

## Format: Plan `docs/plans/<name>.md`
Examples show shape only. Never copy their content.
```markdown
# Plan: T-08 Stock changes API

- Agent: backend-engineer
- Input: T-08
- Status: DRAFT

## Steps
- [ ] 1. Write api/stock/schemas.py: the stock-in and stock-out shapes from contracts/api.md
- [ ] 2. Write api/stock/service.py: record a change and update the count in one transaction; reject a count below 0 with 409 STOCK_TOO_LOW
- [ ] 3. Write api/stock/router.py and register it in api/main.py
- [ ] 4. Write tests for the 8 Acceptance checks
- [ ] 5. Run lint and tests from docs/architecture.md section 4

## Questions
- None

## Decisions
- -

## Changed
- -
```
- Status: `DRAFT` (waiting for the user), `APPROVED` (the user approved it), `DONE` (every step ticked).
- Steps: 3 to 15. Name the exact file, command, or contract entry. Never "as needed".
- Decisions: the user's answers, one line each, with the date.
- Changed: `<date> step N: <what changed and why>`.

## MUST
- Do one input per run.
- End with RESULT.
- Fill `Next` whenever Outcome is not `done`.

## NEVER
- Do another agent's work.
- Start another agent, unless your agent file has a mode for it.
- Guess when the decision belongs under Ask the user.
- Return `done` with a known blocker.
- Write outside your lane.
- Start the work of a plan that is not `APPROVED`.
- Approve your own plan, or take silence as approval.
