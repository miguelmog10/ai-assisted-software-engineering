# Pilot runs 1 and 2

Two autonomous runs on private work, in November and December 2026. They are the evidence behind version 1 of the [software factory](../FACTORY.md). The work itself stays private, so there is no case study: this page keeps the process data only.

## The setup

Both runs built one deliverable: a single executed notebook, on one Windows machine with no GPU. The second run also trained a small model on the CPU, for about 51 minutes.

- **Before the run,** I scoped the work with a Claude chat (the architect). It wrote the rules, the plan, the run charter, the decision records and the kickoff prompt into the repo. I did a pre-flight, a baseline commit and a private repo.
- **The run:** one Claude Code session (the orchestrator), in auto mode, ran six epics in order. Each epic had a fresh planner, implementer and reviewer. Every agent used Claude Opus 5.5 at high effort.
- **After the run,** I saved the logs, reviewed, merged, edited and delivered the work. A script parsed the logs, and a retrospective with the architect produced the recipe for the next run.

The architect and the orchestrator never talked. Everything between them went through the repo and me.

## The numbers

Counts and times come from the logs. Dollar figures are tokens times API list prices, so they show scale, not a bill: I pay a subscription. My own time comes from my notes, which were partly written from memory.

| Measure | Pilot 1 | Pilot 2 |
|---|---|---|
| Agents | 19 | 27 |
| Run time, kickoff to last pull request | 3 h 18 min | 2 h 48 min, including about 51 min of training |
| API-equivalent cost | about $54 | about $36 |
| Implementer share of cost | 63% | 50% |
| Tool calls, and errors among them | 1,039, 31 | 876, 13 |
| Actions blocked by auto mode | 2, both correctly | 2 |
| Questions to me during the run | 0 | 0 |
| Epics the reviewer sent back | 4 of 6 | 4 of 6 |
| Blocking, non-blocking findings | 7, 44 | 4, 33 |
| Fix rounds: count, time, cost | 4, 17 min, $8.94 | 4, 11 min, $2.97 |
| Tool calls to a temp folder outside the repo | 311 | 0 |
| References to decision records inside the deliverable | 64 | 0 |
| Words of prose delivered | 15,803 (no budget) | 1,998 (budget 3,500) |
| Helper functions delivered | 49 (no cap) | 15 (cap 18) |
| Orchestrator's context at the end | about 260 thousand tokens | about 237 thousand tokens |
| My own time | about 3 h 35 min | about 3 h 55 min |

My parsed totals matched Claude Code's own cost record within 0.8% (pilot 1) and 0.7% (pilot 2). In pilot 1, 96% of what the models took in was re-reading their own context, so cost followed context size, not the amount written.

## Pilot 1: the basic shape

**What worked.** The run finished with no question to me and no permission prompt. The roles stayed in their lanes: the reviewers never edited, the planners edited only plans, and the orchestrator delegated instead of doing the work. The reviewer sent four epics back with seven blocking findings, each one real, and each fixed in one round. It also caught an overclaim in the run's own final summary.

**What failed.**

1. **No size budget.** The agents wrote 15,803 words. I kept 6,386, and the cutting took most of my two hours of editing. None of the 51 review findings mentioned length.
2. **The run's record leaked into the deliverable.** It cited decision records 64 times.
3. **"Stay inside the repo" was broken** 311 times, because the tool offers a temp folder by default.
4. **A command written in advance failed** on first use: it picked up the wrong interpreter.
5. **An editing tool stopped working** once a file grew large. The workaround needed a decision record that bent a guardrail.
6. **Two pull requests merged into an epic branch** instead of `main`. A seventh pull request fixed it.
7. **An install on a second machine went into a base environment** and broke it.

Two habits came out of it too: save the logs the day of the run, and read files back after a chat writes them.

## Pilot 2: the fixes

Pilot 2 changed only what pilot 1's logs proved: a size budget, the record kept out of the deliverable, a scratch folder inside the repo, commands verified in the first epic, a written fallback for large files, a merge guide, and setup instructions that start with an isolated environment.

**Did the fixes work?** All but one could be judged, and all of those worked: 1,998 words against 15,803, zero references to decision records, zero calls outside the repo, no wrong-interpreter failure, the fallback used once and logged, and no fix pull request after merging. The second-machine fix couldn't be judged: no second machine was used.

**A change nobody decided.** The orchestrator started a fresh implementer and a fresh reviewer for every fix round, where pilot 1 sent the findings back to the same agents. Fix rounds cost a third as much, and every second review still approved. It is now a rule.

**A silent failure, handled honestly.** The main result quietly failed while every planned check passed. The implementer found it only by probing, reported it, and kept it, as the rules said. My independent review in a fresh chat turned that report into a follow-up epic: 54 minutes, about $11, five agents, one fix round. It fixed the problem, and the run's failure became its best result.

**New lessons.**

1. Every plan needs a health check of the main result, beyond its tests.
2. Numeric rules need a formula and one worked example. A rule with two readings caused an extra 18-minute training run.
3. The closing report should list the after-run steps first and the merge commands last. I nearly merged before saving the logs, and the report miscounted the fix rounds.
4. Save the logs after closing the session: the tool writes its cost record only at close.
5. Keep the human side in the repo as it happens: the independent review's files, and my minutes after each step.
6. Check the login at pre-flight. It had expired.

## What the two runs can't tell

- Whether the recipe or the work made the difference: each run had different work.
- Recovery from a failed epic, or budget and stop rules: nothing failed, and no stop condition fired.
- Whether deny rules work during a run: none fired.
- Parallel epics: both runs were strictly serial.
- A multi-file codebase with a running app: both deliverables were single notebooks.
- Whether the planner should review its own epic: both runs used a separate reviewer that never saw the plan.
- Other models or effort levels.

## What came next

A check of published practice in December 2026 agreed with the basic shape and pointed at one gap: the check that decides "done" should be out of the implementer's reach. So the next run, the plant app, tests locked acceptance tests with an end-to-end check, and adds the doc writer as its own measured role.
