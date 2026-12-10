<!--
From AI-Assisted Software Engineering templates v1.4.0 (CC0 1.0):
https://github.com/miguelmog10/ai-assisted-software-engineering/tree/v1.4.0/templates/factory
Keep the two lines above. Delete the rest of this comment once you have filled it in.

Use it: the orchestrator copies it to dev/handoffs/epic-N.md at the start of each epic.
Serves: FACTORY.md rules F6, F9, F13; playbook rule 3.
-->

# Epic N: <name>

- **Branch:** `epic-N-<slug>`  **Base:** `<previous branch or main>`
- **Pull request:** <link, added by the orchestrator>
- **Locked acceptance tests:** <folder and commit, added by the orchestrator>
- **Status:** planning | implementing | in review | fixing | docs | closed
- **End state:** done | done with issues | blocked: question | failed: no progress | failed: budget
- **Started / closed:** <local time> / <local time>

## Plan

_Written by the planner. Under about 60 lines._

### Steps

1. <what, where, and the output that shows it worked>

### Reuse

### Size

_The budget for this epic from PLAN.md, and how the steps fit inside it._

### Decisions to make

### Risks and fallbacks

### Acceptance tests

| Criterion (from PLAN.md) | Test | Fails before implementation? |
|---|---|---|

## Implementation report

_Written by the implementer. Updated after each fix round._

| Criterion | Met / partly / not met | Evidence (file, test, commit) |
|---|---|---|

- **Size:** <counts> against <budget>
- **Commits:**
- **Decision records written:**
- **Blocked or skipped:**
- **Tests that look wrong (never edited):**
- **Unsure about (for the review):**

## Review

_Verdicts from the reviewer, pasted in by the orchestrator. One block per round._

## Docs

_Written by the doc writer: the files changed, the word count against the budget, and the
What's New entry. Or "no user-facing change"._

## Open issues

_Findings left after two fix rounds, or anything deferred. Empty if none._

## Failure report

_Only when the end state is blocked or failed. Written so the next session can start from
it without reading the logs._

- **Last commit where the tests passed:**
- **Branch:**
- **Tests passing / failing:**
- **What was tried:**
- **Suspected cause:**
- **The exact next step:**
- **For "blocked: question", the question and two or three options:**

## Handoff to the next epic

_Written by the orchestrator when the epic closes._

- **What now exists:** what the next epic can rely on.
- **How to run it:** see `dev/ENVIRONMENT.md`; note anything that changed.
- **Do not assume:** traps, and things that look finished but are not.
