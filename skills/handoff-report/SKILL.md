---
name: handoff-report
description: The one format for asking another agent to act. Used by every agent.
---

# handoff-report

## Steps
### 1. Check you need one
- Your work is blocked by, or shows a problem in, another agent's area.
- Never fix it yourself.

### 2. Write `handoffs/H-NNN.md`
- NNN is the next free 3-digit number. Create `handoffs/` if it is missing.
- Other agents may write handoffs at the same time. With Bash, reserve the number with this command. It creates the empty file and prints its ID. Then write into that file.
  - `mkdir -p handoffs; n=1; until (set -C; : > "handoffs/H-$(printf %03d $n).md") 2>/dev/null; do n=$((n+1)); done; echo "H-$(printf %03d $n)"`
- One problem per handoff.

### 3. Block your task if needed
- Set it `blocked` in `docs/tasks.md` and add `[H-NNN]` after its title.

### 4. Report it
- List it under `Handoffs` in your RESULT block. If it stops you, name it in `Next` (`skills/flow`).

## Format
```
# H-NNN <short title>
- From: <agent>
- To: <agent>
- Type: blocked | contract-mismatch | bug | gap | ship-block
- R-ID: R-xx
- Task: T-xx
- Status: open

## Expected
<what the spec says, with the file>

## Actual
<what you saw>

## Reproduce
- <step>

## Request
<one sentence: what the recipient must do>
```

## Who to send it to
- Backend response or validation differs from the contract: backend-engineer
- Frontend sends data that breaks the contract, or the UI differs from the design: frontend-engineer
- AI tool or LLM integration differs from the AI contract, or query generation is wrong: ai-engineer
- Table, column, key, index, migration, or seed data missing or wrong against `docs/schema.md` or the contract: database-engineer
- Docker, compose, deploy, or env problem: devops-engineer
- API contract, AI contract, task spec, or architecture wrong or incomplete: architect
- Requirement unclear, missing, or contradictory: product-owner
- Screen missing or wrong: ui-ux-designer

## When you receive one
- Fixed: set `Status: resolved` and add `Resolution: <one line>`.
- Disagree: set `Status: rejected` and add `Reason:`. The sender may send it to the architect.
- Remove `[H-NNN]` from the blocked task title.

## MUST
- Name the source of truth under Expected (`contracts/api.md`, `docs/schema.md`, `docs/tasks/T-NN.md`, `docs/stories/R-NN.md`, `design/...`).
- Be concrete: endpoint, field, status code, file path, screen.

## NEVER
- Edit files outside your ownership to resolve it.
- Put two problems in one handoff.
