<!--
From AI-Assisted Software Engineering templates v1.4.0 (CC0 1.0):
https://github.com/miguelmog10/ai-assisted-software-engineering/tree/v1.4.0/templates/factory
-->

# Factory templates: the run kit

The files for one autonomous run of the [software factory](../../FACTORY.md), generalized from the two pilot runs. They are written for Claude Code. Copy them into a new project folder and fill them in with your architect chat.

Text in `{{DOUBLE_BRACES}}` is a blank to fill in. Search for `{{` to find them all. Before the run, nothing should still contain double braces.

## What's here, and where it goes

| File | Goes to | What it is |
|---|---|---|
| `LAUNCH.md` | Stays with you | Your steps before the run, up to the opening message for the architect chat |
| `CLAUDE.md` | Project root | The rules every agent follows |
| `PLAN.md` | Project root | Epics, acceptance criteria, locked tests, size budget, health check, stop rules |
| `gitignore.txt` | Project root, renamed `.gitignore` | Keeps scratch work, logs and protected files out of git |
| `dev/RUN_CHARTER.md` | `dev/` | How the orchestrator runs the epic loop, the end states and the stop rules |
| `dev/PREFLIGHT.md` | `dev/` | Your steps between the filled-in files and the kickoff |
| `dev/ENVIRONMENT.md` | `dev/` | The first epic records the commands that work on this machine |
| `dev/RUN_LOG.md` | `dev/` | The append-only timeline |
| `dev/handoffs/TEMPLATE.md` | `dev/handoffs/` | One file per epic: plan, report, verdicts, end state, failure report |
| `dev/HUMAN_REVIEW_CHECKLIST.md` | `dev/` | Your review after the run |
| `dev/MERGE_GUIDE.md` | `dev/` | How to merge stacked pull requests safely |
| `claude-config/` | `dev/claude-config/`, then `.claude/` in pre-flight | Settings with deny rules, and the four role files |
| `KICKOFF_PROMPT.md` | Stays with you | The prompt that starts the run |
| `AFTER_THE_RUN.md` | Stays with you | Your steps from the closing report to the retrospective |
| `MY_RUN_NOTES.md` | `outputs/`, not in git | Your minutes and notes, filled in as you go |
| `RETROSPECTIVE_PROMPT.md` | Stays with you | The prompt for the retrospective with the architect |

Decision records use the [ADR template](../adr.md), copied to `dev/decisions/` and numbered from `0001`.

## What changed from the pilot runs

- **A separate reviewer role,** as in both pilots. The planner no longer reviews its own epic.
- **Locked acceptance tests:** the planner writes them before any code, and the reviewer checks they were not changed. For a user interface, at least one test drives the running app.
- **Turn ceilings** for every role, five named end states, and a failure report.
- **A doc writer** after each approved epic, with a budget.
- **The deliverable is not assumed to be a notebook.** Fill in your stack.

The pilot runs never tested the last four items. Each one is labeled in [FACTORY.md](../../FACTORY.md).

## Measuring the run

The pilots used small scripts that parse Claude Code's session logs into one metrics file and build a report with one run beside another. They are not published yet. Until they are, save the logs anyway (see `AFTER_THE_RUN.md`): they are the only full record of cost and time.
