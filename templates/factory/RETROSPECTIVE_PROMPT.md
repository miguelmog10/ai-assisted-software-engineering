<!--
From AI-Assisted Software Engineering templates v1.4.0 (CC0 1.0):
https://github.com/miguelmog10/ai-assisted-software-engineering/tree/v1.4.0/templates/factory
-->

# Retrospective prompt

For the architect chat, after Parts 1 and 2 of `AFTER_THE_RUN.md`. Fill in the brackets,
then paste everything below the line.

---

Hi! The run is finished, and I'd like you to do the retrospective. This run tested
[the one change]. The main question is whether it helped, and what the next run tests.

## Goal

In order of importance:

1. **The one change for the next run,** and why that one. Fixes for problems the logs
   prove can come along. "Run it again unchanged" is a valid answer.
2. **Recommendations,** one page, in three groups, each with its evidence: clearly
   needed, worth trying, keep as is.
3. **A short report** with the numbers beside the last run's.

## What to compare with the last run

- Each epic's end state, and why.
- Blocking findings per epic, and whether each was real.
- Fix rounds: count, time and cost.
- Whether the locked acceptance tests stayed locked, and whether any turned out wrong.
- The doc writer's time and cost, measured apart so they can be subtracted.
- The size of the product against the budget.
- What the independent review still caught.
- My own time, from my notes.

## Where everything is

- The repo, on `main` after the merge, with `CLAUDE.md`, `PLAN.md` and `dev/`.
- In `outputs/` (not in git): `logs/`, `snapshots/`, `review/` and `MY_RUN_NOTES.md`.
- The last run's numbers: [where].
- Anything else: [or "nothing"].

## Limits

- **Use scripts, not reading,** for the logs. Open single log lines only to check a
  finding.
- **Show me your plan first,** with what you can and can't measure. Wait for my go.
- **Write only in `outputs/`.** Don't change tracked files.
- **Show your evidence:** which numbers come from the logs, which from my notes, which
  are estimates. Dollar figures are API-equivalent estimates.
- **Small samples:** say when a difference could come from the work, not the change.
- **Write for me:** plain words, short paragraphs.
