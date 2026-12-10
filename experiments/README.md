# Experiments

Each autonomous run of the [software factory](../FACTORY.md) is an experiment: it tests one change, and its retrospective decides the next one. This folder keeps the record, so a rule in the factory can point to the run that earned it.

| # | Run | Date | What it tested | Record |
|---|---|---|---|---|
| 1 | Pilot run 1 | 2026-11-22 | The basic shape: one orchestrator, a planner, implementer and reviewer per epic, six epics, no human during the run | [Pilot runs](pilot-runs.md) |
| 2 | Pilot run 2 | 2026-12-02 | Pilot 1's seven fixes, changed together because the logs proved each problem | [Pilot runs](pilot-runs.md) |
| 3 | Plant app, release 1 | Planned | Locked acceptance tests, including an end-to-end check, plus the doc writer, measured as its own role. Epics in series | Case study to come |
| 4 | Plant app, release 2 | Planned | A parallel wave of two or three epics, with an integrator | Case study to come |

The numbering starts with the factory. [Knowledge Automata](../case-studies/knowledge-automata/), the first case study, came before it: I ran its handoffs by hand, one at a time.

## What goes in a record

- What was tested, and what stayed the same on purpose.
- The numbers, each from the logs, from my notes, or marked as an estimate.
- What worked, what failed, and what the run can't tell.
- The one change for the next run, and why that one.

Pilot runs on private work publish the process data only: counts, times, costs and lessons. No content from the work itself.
