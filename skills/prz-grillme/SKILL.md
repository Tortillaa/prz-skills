---
name: prz-grillme
description: Interviews the user relentlessly about an idea, feature or design, one question at a time, until there is shared understanding, then saves the full record (decisions, constraints, acceptance criteria) to .prz/<slug>/grill.md. Use when the user says "grill me", "interrogate my idea", "stress-test this plan" or "question me about this feature".
disable-model-invocation: true
---

# prz-grillme

Interrogate an idea until every important branch of the decision tree is
resolved, then save the result so `prz-plan` and `prz-review` can build on it.

## Conventions

- Output file: `.prz/<slug>/grill.md` in the target project. The slug is
  kebab-case; `repo` is reserved.
- Talk to the user in the language they write in. Generated markdown is in
  English.
- Decisions get IDs `D-n`, acceptance criteria get IDs `AC-n`. Never renumber
  existing IDs; append new ones.

## Workflow

### 1. Set up

1. Restate the idea in one sentence and propose a slug. If the user gave no
   idea, list the existing `.prz/*/` folders and ask which to continue.
2. If `.prz/<slug>/grill.md` exists, show its open questions and ask whether to
   **resume** (append a new session) or **start over**. To start over, first
   rename the old file to `grill-<YYYY-MM-DD-HHMM>.md`. If `plan.md` exists,
   warn that its `D-n` and `AC-n` references point to the old grill and that it
   must be planned again.
3. Pick the branches that matter for this idea (see the list below), name the
   ones you would skip and why, and let the user correct the selection. A small
   change may need only two or three.
4. Create `.prz/<slug>/grill.md` from
   [assets/grill-template.md](assets/grill-template.md) with status `open` (when
   resuming, add a session log entry instead). List the pending branches under
   "Open questions".

### 2. Grill

- Ask **one question at a time**. Every question includes your recommended
  answer and why.
- Walk the selected branches one by one, finishing a branch before moving on:
  goal, users, scope, constraints, behavior, edge cases, data, errors and
  failure modes, security, testing, rollout.
- When the codebase can answer a question, explore it and state what you found
  instead of asking.
- Push back on vague answers ("it should be fast" -> "under what latency, for
  what load?"). If an answer contradicts an earlier one, point it out and
  record how it was resolved.
- Turn each settled answer into a decision (`D-n`) and, where it is verifiable,
  an acceptance criterion (`AC-n`).
- **Save after every branch**: update `grill.md` with the new decisions and
  criteria and remove the branch from "Open questions", so an interrupted
  session loses at most one branch.

### 3. Close

Stop when the user says so or every selected branch is resolved.

1. Summarize the decisions, acceptance criteria and open questions; ask for
   confirmation or corrections.
2. Update `.prz/<slug>/grill.md` with the corrections and complete the session
   log entry. Set status to `complete`, or leave it `open` if open questions
   remain.
3. Suggest the next step: `prz-plan` with the same slug.

## Example question

> **Error handling (D-4).** When the payment provider times out, should the order
> stay pending and retry, or fail immediately?
> Recommended: **keep it pending and retry 3 times with backoff** — timeouts are
> usually transient and failing loses the sale. Accept?
