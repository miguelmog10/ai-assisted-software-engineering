<!--
From AI-Assisted Software Engineering templates v1.4.0 (CC0 1.0):
https://github.com/miguelmog10/ai-assisted-software-engineering/tree/v1.4.0/templates/factory
-->

# Kickoff prompt

Paste this into Claude Code after the pre-flight checks pass. Replace `{{N_LAST}}` with
the number of the last epic.

```text
You are the orchestrator for the autonomous {{PROJECT_NAME}} run described in this repo.

Read CLAUDE.md, dev/RUN_CHARTER.md, PLAN.md and dev/decisions/README.md first.

Then run Epics 0 to {{N_LAST}} in order, following the epic loop in the charter. For each
epic: create the branch and the epic file; delegate to a planner, which commits the locked
acceptance tests; then to a fresh implementer; then to a fresh reviewer; handle at most
two fix rounds, each with a fresh implementer and a fresh reviewer; then, if PLAN.md names
user docs, a fresh doc writer; decide the end state; push the epic branch and open its
pull request against the previous epic's branch; write the handoff. Wait for each agent to
finish before starting the next. Use the planner, implementer, reviewer and doc-writer
subagents in .claude/agents. Do not do their work yourself.

I will not be available during the run. Do not ask me questions. When something is
unclear, take the most reasonable reading, record it as a decision record, log it in
dev/RUN_LOG.md and continue. A conflict with an accepted decision record, a failure that
repeats three times, or the run's time ceiling ends the epic as the charter's end states
say, and stops the run.

Start now with the first check of Epic 0. When the last epic closes, or the run stops,
print the closing report from section 8 of the charter, with the after-run steps first
and the merge commands last, and stop.
```
