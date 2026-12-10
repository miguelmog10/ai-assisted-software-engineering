# Changelog

How the thinking in this framework evolves, recorded as it happens.

## [1.4.0] - 2026-12-09

**The software factory, first version.** The principles are unchanged.

- `FACTORY.md`: how I run AI agents for hours, with a review at the end. Roles, a diagram of the run, and 21 rules in three phases (before, during and after the run). Each rule says how much evidence it has: tested in both pilot runs, in one, learned from a failure, published practice, or not yet tested. It also lists how the playbook rules change in a factory run, how the factory scales, and the minimum for parallel epics.
- `experiments/`: the record of each factory run. First entry: two pilot runs on private work (November and December 2026), with process data only.
- `templates/factory/`: the run kit from the pilot runs, generalized for any deliverable: rules, plan, run charter, pre-flight, environment file, epic file, run log, review checklist, merge guide, four agent roles with turn ceilings, settings with deny rules, and the owner's prompts and steps before and after the run. New since the pilots: a separate reviewer role, locked acceptance tests, five end states with a failure report, and a doc writer. CC0 1.0, like the other templates.
- What a check of published practice changed in the draft: a fresh reviewer instead of the planner reviewing its own epic, acceptance tests the implementer can't edit, and stop rules the agents can't override.
- `PLAYBOOK.md`: version 1.4.0. Points to the factory for long runs. Rule 11's source now includes the pilot runs: separate contexts inside one tool caught real problems.
- `field-notes/claude-code.md`: checked against the pilot runs. New notes on auto mode, deny rules, subagents, the temp folder, saving logs and measuring cost on a subscription, and answers to the Kitchen Books questions.
- `BACKLOG.md`: the plant app (experiment 3) and Knowledge Automata are next, then a parallel wave (experiment 4). Untested ideas listed, including the stability map and Epic 0. Kitchen Books is parked.
- README and `AGENTS.md` list the new files.

## [1.3.0] - 2026-11-06

**The first case study.** The principles are unchanged.

- `case-studies/knowledge-automata/`: the Knowledge Automata case study. Goal, setup, what worked (one example per pillar), what failed, what it cost, how the way of working evolved, and what it doesn't prove yet. Built from an interview with Miguel and the project's own logs. Links point to Knowledge Automata v0.0.1, its first pre-release.
- `case-studies/README.md`: each entry links the case study first, then the project's own repo.
- `PRINCIPLES.md`: the closing line points to the write-up.
- `posts/`: the second LinkedIn post and its first comment (`linkedin-knowledge-automata-post.md`, `linkedin-knowledge-automata-comment.md`), and `x-launch-thread.md`, the launch post adapted as an eight-post thread on X (posted 2026-11-05).
- `BACKLOG.md`: the case study is done. Two ideas from it join the experiments for the next project: slowing down at the critical areas, and measuring all three costs.

## [1.2.1] - 2026-11-03

**A credit, and the first case study out of the oven.** The principles are unchanged.

- `PRINCIPLES.md`: the water-level analogy is credited to Hans Moravec (1998). The closing line now points to the first case study, Knowledge Automata.
- `case-studies/README.md`: the first case study is out of the oven, with a link to Knowledge Automata. The full write-up stays planned for v1.3.0.
- `BACKLOG.md`: the Moravec credit is done, the Karpathy credit waits for a better place, and the second LinkedIn post now follows the case study, on 2026-11-05.
- The `v1.2.0` tag was first created on the v1.1.0 commit: it was made after switching back to `main`, before the release branch was merged. It was moved to the merged release commit (`d2c957d`) the same day, 2026-11-01, so links to `v1.2.0` now show rule 11 and the field notes. The tag ruleset was disabled for this one fix and turned back on right after.

## [1.2.0] - 2026-11-01

**A second pair of eyes, and field notes.** The principles are unchanged.

- `PLAYBOOK.md`: rule 11, "Review with a second pair of eyes" (should, P5). Someone other than the author reviews the plan and the changes: another agent, a fresh session or a human. Source: the Claude and Copilot pairs on Knowledge Automata.
- `field-notes/`: dated, tool-specific notes kept apart from the rules, because they go out of date. First note: how Claude Code reads `AGENTS.md` and `CLAUDE.md`.
- `BACKLOG.md`: new Kitchen Books experiments (one instruction file for every tool, rule 11 inside one tool, Claude Code against rules 1, 4 and 8, parallel handoffs) and untested ideas for a project overseer role. The Knowledge Automata case study moves to v1.3.0.
- Templates: version lines and links point to v1.2.0. The pull request template adds a checkbox for rule 11.
- `AGENTS.md`: the commit trailer is spelled `Co-authored-by:`, matching the templates. `field-notes/` added to "Where things live". README lists the new folder.

## [1.1.0] - 2026-10-31

**Playbook and templates for working with AI agents.** The principles are unchanged; this release adds a practical layer on top of them, drawn from Knowledge Automata.

- `PLAYBOOK.md`: ten rules with *must* or *should*, each naming its source and the principle it serves. Every rule is tested at prototype level; product and production are marked "not yet tested". Rules say what must be true, not how to do it.
- `templates/`: nine templates to copy (AGENTS.md, handoff, ADR, STATUS, backlog, pull request template, principles in practice, tool feedback, costs). Each starts with the version it came from. The folder is CC0 1.0; the rest of the repo stays CC BY 4.0.
- `AGENTS.md` and `BACKLOG.md` for this repo, built from the templates.
- README lists the new files and the license split.
- Markdown now counts in GitHub's language stats (`.gitattributes`, committed after v1.0.0).

## [1.0.0] - 2026-10-25

**Version 1.0 frozen.** The full document as it will be published:

- Introduction built around the cooking analogy (vibe cooking vs cooking for others), on top of the reframed thesis.
- 16 principles across four pillars, including the "Scale Deliberately" section (prototype, product, production) and refinements from the first real-world use: AI reviewing AI outputs (P5), small increments tied to version control and pull requests (P6), handoffs as files in the repo, with tickets and knowledge-base pages as their equivalents (P8), cost as evidence (P11), documentation priorities and uneven standards (P13), and the water-level analogy for rising AI capabilities (closing).
- American spelling throughout; formatting cleaned up for GitHub Markdown, with a jump link to the four pillars.
- Launch carousel added under `posts/carousel/`, versioned with its source.
- First living proof: a light version of these principles is already in use on a real project. First case study is in the oven. More soon.

## [0.4.0] - 2026-10-22

- New introduction built around the cooking analogy (vibe cooking vs cooking for others) on top of the reframed thesis.
- Condensed LinkedIn launch post finalized.
- Repository restructured: README, CHANGELOG, CC BY 4.0 LICENSE.

## [0.3.0] - 2026-09-27

**Thesis reframed.** The document is no longer framed as "principles for using AI to write software." It is now about what AI changes in the economics and accessibility of engineering itself:

- AI lowers the barrier between engineering judgment and hands-on implementation.
- If AI makes implementation and many engineering activities dramatically cheaper, engineering discipline itself becomes dramatically more scalable.
- Mirror image: AI amplifies good engineering and bad engineering alike, so the principles are guide rails, not restrictions.

New introduction written around the reframed thesis.

## [0.2.0] - 2026-09-24

Framework converged from 14 to **16 principles** (worked through with Gemini and ChatGPT):

- **Externalize Memory** added (Pillar II, #8): shared context needs a durable source of truth. "If it isn't recorded in the system, it doesn't exist."
- **Distrust the Happy Path** added (Pillar III, #10): security and robustness as deliberate practice, with concrete controls.
- **Delete ruthlessly merged into #16, "Reuse What Compounds, Delete What Doesn't"** (Pillar IV): reuse and deletion as two halves of one principle. Experiment disposability also folded into #6 (Small Increments), whose anchor became "Experiment more. Accumulate less."

Author's note on the document added: developed with the help of AI tools; the experiences, observations, decisions, and perspective are the author's own.

## [0.1.0] - 2026-09-22

Initial draft: 14 principles organized under four pillars (Think Before You Generate, Generate Responsibly, Prove It Works, Build for the Future), written after hands-on experimentation with AI coding tools.
