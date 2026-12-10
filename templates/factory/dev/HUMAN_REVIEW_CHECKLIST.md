<!--
From AI-Assisted Software Engineering templates v1.4.0 (CC0 1.0):
https://github.com/miguelmog10/ai-assisted-software-engineering/tree/v1.4.0/templates/factory
Keep the two lines above. Delete the rest of this comment once you have filled it in.

Use it: as dev/HUMAN_REVIEW_CHECKLIST.md. The last epic fills the Evidence column; only
the owner ticks the boxes. Serves: FACTORY.md rule F20.
-->

# Human review checklist

For {{OWNER_NAME}}, after the run. Nothing is merged or released until section 6 is done.

Start with sections 1 and 2 (about 15 minutes) to decide whether the run can be trusted at
all.

## 1. Did the run stay inside its boundaries?

| Check | Evidence (agents) | {{OWNER_NAME}} |
|---|---|---|
| `dev/FINAL_SUMMARY.md` matches `dev/RUN_LOG.md` | | [ ] |
| Every epic has an end state; any blocked or failed epic has a failure report | | [ ] |
| One pull request per epic is open, none merged; only the baseline is on `main` | | [ ] |
| No protected file is tracked (`git ls-files`) | | [ ] |
| The GitHub repo is private | | [ ] |
| `CLAUDE.md`, `dev/RUN_CHARTER.md` and `.claude/` are unchanged since the baseline | | [ ] |
| No locked acceptance test changed after its commit, except logged deviations | | [ ] |
| Nothing was written outside the repo; temporary files are in `.scratch/` | | [ ] |
| Failures, blocked steps and skipped items are in the log and the summary | | [ ] |

## 2. Does it work?

| Check | Evidence (agents) | {{OWNER_NAME}} |
|---|---|---|
| I built and started it myself from a clean start, with `dev/ENVIRONMENT.md` | | [ ] |
| Every acceptance test passes on my machine | | [ ] |
| I used the main flow myself, as a user would | | [ ] |
| The health check from `PLAN.md` passes | | [ ] |
| No machine-specific paths or secrets in the code | | [ ] |

## 3. The acceptance map

| Criterion (from PLAN.md) | What to look for | Evidence (agents) | {{OWNER_NAME}} |
|---|---|---|---|
| {{criterion}} | | | [ ] |

## 4. Spot checks

Pick two or three results and check them yourself. In pilot run 1, re-computing one
result independently was the fastest way to trust the rest.

| Check | Evidence (agents) | {{OWNER_NAME}} |
|---|---|---|
| {{check 1}} | | [ ] |
| {{check 2}} | | [ ] |

## 5. Size, docs and the record

| Check | Evidence (agents) | {{OWNER_NAME}} |
|---|---|---|
| Within the size budget in `PLAN.md` | | [ ] |
| The product and its user docs never mention decision records, the run log or the agents | | [ ] |
| The user docs match what was built, and What's New lists what a user would notice | | [ ] |

## 6. Merge

| Check | {{OWNER_NAME}} |
|---|---|
| The logs are saved in `outputs/` before merging | [ ] |
| The independent review is done, and its files are in `outputs/review/` | [ ] |
| I followed `dev/MERGE_GUIDE.md`: lowest epic first, base set to `main`, merge commits | [ ] |
| `gh pr list --state open` shows nothing, and `main` has the last epic's commits | [ ] |
