<!--
From AI-Assisted Software Engineering templates v1.2.0 (CC0 1.0):
https://github.com/miguelmog10/ai-assisted-software-engineering/tree/v1.2.0/templates
-->

# Backlog

## Now

- **The plant app, experiment 3:** the first full run of the [software factory](FACTORY.md), and its first case study. A greenhouse plant inventory web app, built from a short product brief with the [factory templates](templates/factory/), epics in series. It tests locked acceptance tests with an end-to-end check, and adds the doc writer as its own measured role. Everything else stays as in pilot run 2.
- **Knowledge Automata, finished through the factory:** a new architect session onboards to the existing repo and runs the remaining epics and stretch goals on factory v1. It starts after the plant app and won't get the plant app's lessons, which keeps it a clean second data point.

## Next: experiment 4, a parallel wave

The plant app's second release runs two or three epics at the same time. Before it starts:

- The architect marks each parallel epic's boundary: the folders it owns, shared files frozen or given one owner, interfaces agreed.
- Each epic works in its own worktree and can start its own copy of the app (a port offset per worktree).
- An integrator merges one epic at a time onto the latest `main` and runs the full test suite after each. A failing branch goes back to its own agents.

This was "parallel handoffs" in the Kitchen Books experiments below.

## Ideas not tested yet

Each waits for a run that can show it. None is a rule.

- **The planner checks plan conformance.** My manual habit was for the planner to review its own epic. The evidence points to a separate reviewer (factory rule F10). If I test it again, it's as a second check, "did we build what the plan said", next to the fresh reviewer.
- **A stability map.** The docs mark each area of the product as settled (change with care) or open for change, linked to its decision records, and the map is updated at every epic close. A later team, agent or provider then knows where it can move fast.
- **Epic 0 for quick validation.** The first planner runs short interviews with three or four persona agents and sharpens the acceptance criteria before Epic 1. It may refine requirements, never change scope. Real discovery stays with me and the architect, before the run.
- **Splitting a long run** into two sessions at an epic boundary. The orchestrator reached about 237 to 260 thousand tokens of context over six epics.
- **The epic loop as a saved workflow script,** so runs are reproducible and compare cleanly.
- **A reviewer from a different model family,** or Claude Code's multi-agent code review, to break shared blind spots.
- **A pre-approved diagnostic rerun:** when the health check fails, the run may change one thing and try once more, with a success test set first. Pilot run 2's follow-up epic did this after my review, and it worked once.
- **Analysis as short notes instead of prose drafts,** for deliverables where the writing must be mine.
- **Does the planner's detailed plan still earn its cost?** Anthropic removed similar scaffolding from its own harness as models improved.
- **Publish the measuring scripts** from the pilot runs: the log parser, the report builder and the size counter, once cleaned of anything private.

## Kitchen Books (parked)

Kitchen Books was the second project, planned to test the v1.2.0 templates in Claude Code. I started it, then paused it for other work. It may restart later through the factory. Its experiments, with what the pilot runs answered since:

- **One instruction file for every tool.** Not tested. See [field-notes/claude-code.md](field-notes/claude-code.md).
- **Copilot instructions.** Not tested.
- **Rule 11 inside one tool.** Answered in part by the pilot runs: separate Claude contexts caught real problems. See playbook rule 11.
- **Claude Code against rules 1, 4 and 8.** Answered in part: see [field-notes/claude-code.md](field-notes/claude-code.md).
- **Parallel handoffs.** Moved to experiment 4.
- **All three costs.** The pilots measured agent cost from the logs and my time from notes. The notes were partly from memory, so the run notes template now asks for minutes after each step.
- **Slow down at the critical areas.** Not tested. The factory's ADR conflict rule (F14) is a first, narrow form of it.

A supervisor I tried in Kitchen Books, the "Michelin inspector", was an early, untested take on the architect's high-level review.

## Ideas not tried yet: an overseer role

The factory's architect and orchestrator now play most of this role. What's still untested:

- **Review triggers.** The overseer suggests when the project needs something heavier: an architecture review, a big refactoring, a security pass, and which model fits.
- **Overseer handoffs.** When the architect's chat gets too long, it hands off to a fresh one: project state, open risks and roadmap thinking.

## Later

- **Filled-in examples** next to each template, taken from a real project and redacted where needed.
- **Product and production evidence** for each playbook rule, from a project that runs at those levels.
- **Compare the principles in practice logs** across five to ten projects.
- **Practices Knowledge Automata recommends but hasn't tried yet:** a trailer check in CI, a session-close checklist or skill, and a changelog generated from Conventional Commits.
- **Per-file license tags** ([REUSE](https://reuse.software/)) if the folder rule for `templates/` stops being enough.
- **Checks for this repo:** a link check and an em dash check in CI.
- **A logo or personal mark** (discussed, deferred).

## Carried over from v1.0

- Lessons from an earlier handoff: chat compaction, "AI is a second opinion, not an authority", naming roles by tool, and examples for each principle. (Running logs are now playbook rule 7.)
- Principle 14's anchor quote nearly duplicates Principle 7's.
- Credit Karpathy for "vibe coding" somewhere it reads as the compliment it is, not next to "bad" (held back in v1.2.1).

## Open questions

- **Handoff size.** Is there a useful size limit? Knowledge Automata's handoff 006 reached 55 KB. In the factory, the planner's plan is capped at about 60 lines.
- **Where the line sits between the playbook and the factory,** once the factory has product-level evidence. They may merge.
