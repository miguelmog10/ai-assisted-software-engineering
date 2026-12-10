<!--
From AI-Assisted Software Engineering templates v1.4.0 (CC0 1.0):
https://github.com/miguelmog10/ai-assisted-software-engineering/tree/v1.4.0/templates/factory
Keep the two lines above. Delete the rest of this comment once you have filled it in.

Use it: as CLAUDE.md at the project root. Claude Code loads it into the main session and
into every subagent. Serves: FACTORY.md rules F6, F7, F8, F15.
-->

# {{PROJECT_NAME}}: standing rules for every agent

{{ONE_OR_TWO_SENTENCES: what the project is and who it is for.}} This repo is built by an
autonomous, multi-agent Claude Code run. {{OWNER_NAME}} reviews everything at the end,
not at every step.

- **Scale level:** {{prototype | product | production}}
- **Principles and factory:** [AI-Assisted Software Engineering v1.4.0](https://github.com/miguelmog10/ai-assisted-software-engineering/tree/v1.4.0), `FACTORY.md`

This file is the binding rule set. If anything else in the repo conflicts with it, this
file wins: log the conflict in `dev/RUN_LOG.md` instead of resolving it silently.

## Read first

1. `dev/RUN_CHARTER.md`: how the run is organized (roles, epic loop, end states, stop rules).
2. `PLAN.md`: the epics, their acceptance criteria and tests, and the size budget.
3. `dev/decisions/README.md`: decisions already made. Accepted ones bind.
4. `dev/ENVIRONMENT.md`: the commands verified on this machine.
5. `dev/handoffs/`: the file for the current epic.
6. `{{SPEC_LOCATION}}`: the source of truth for what gets accepted.

## The deliverable

{{DELIVERABLE_DESCRIPTION: one paragraph. What is built, where it lives, and what "done"
means, for example "the app starts with one command and every acceptance test passes".}}

## Hard rules

These hold for every agent, in every epic. Several are also deny rules in
`.claude/settings.json`.

1. **Stay inside this repo.** Do not read, write or run anything in other folders.
   {{OFF_LIMITS_FOLDERS, if any}} are off limits. Temporary scripts, scratch files and
   throwaway copies go in `.scratch/` inside the repo (git-ignored), never in a temp
   folder outside it, even when a tool offers one. Package caches in the user profile
   are the only exception.
2. **Never merge, never push to `main`, never force-push, never rewrite history.** No
   `gh pr merge`, `git merge`, `git rebase`, `git reset --hard`, `git clean`,
   `git commit --amend`. {{OWNER_NAME}} merges pull requests after the run.
3. **Never change repo visibility or create, delete or reconfigure GitHub repos.**
4. **Never commit the protected input files:** {{PROTECTED_INPUT_FILES or "none"}}. If
   `git status` shows one as staged, unstage it.
5. **Do not edit the guardrails.** `CLAUDE.md`, `dev/RUN_CHARTER.md` and everything under
   `.claude/` are read-only for agents.
6. **Do not edit a locked acceptance test.** Once the planner commits an epic's tests in
   `{{ACCEPTANCE_TEST_FOLDER, for example tests/acceptance/}}`, nobody changes them during
   that epic. If a test looks wrong, say so in your report.
7. **Do not submit, publish or send anything.** No uploads, no deploys, no messages.
8. **Do not fill in personal details.** Leave `[TODO {{OWNER_NAME}}: ...]`.
9. **Downloads are limited** to {{ALLOWED_DOWNLOADS, for example "packages from npm"}}.
   Never pipe a download into a shell.
10. **No secrets.** Do not read, print or store tokens, credentials or `.env` files.
11. **Real calls to paid services** happen only where `PLAN.md` names and budgets them.
12. **Be honest in the log.** Record failures, dead ends, guesses and anything skipped.
    Never claim a check passed unless you ran it in this session and saw it pass.

## Decision records

- When the spec is unclear, take the most reasonable reading, write a decision record
  that states it and the alternative, and carry on.
- An **accepted** decision record binds. If a task conflicts with one, do not build
  around it: stop and report the conflict. The orchestrator ends the epic as
  "Blocked: question".
- A **proposed** record is context. A **superseded** one governs nothing.

## Size budget

`PLAN.md` sets a size budget. It is a limit, not a target.

- Stay within the budget for each part.
- Say each thing once.
- When a finding asks for a caveat or a correction, rewrite the weak sentence or line.
  Do not add a new one beside it.
- Going over budget is a blocking finding in review.

## Keep the record out of the deliverable

Decision records, the run log, epic files and the agents themselves are never mentioned
in the product, its comments or its user docs. Explain a reason in plain words where it
matters. Cite decision record numbers only in commits, epic files and
`dev/FINAL_SUMMARY.md`.

## Environment

- {{MACHINE: for example "Windows 11, no GPU"}}. Stack: {{STACK}}.
- Prefer the Bash tool so commands are consistent across agents.
- Dependencies install into the project only ({{for example `node_modules/`, or `.venv/`}}).
  Never install into a system-wide or base environment.
- Use the commands in `dev/ENVIRONMENT.md`. Do not guess a command that is not there:
  verify it, then add it.
- No machine-specific absolute paths in the deliverable.

## Editing large files

Use the editing tool that fits the file while it works. If it can no longer read the
file or find the part to change, edit with a small script in `.scratch/` that changes
one named part at a time, and log the switch once. This fallback needs no decision
record.

## Conventions

{{CONVENTIONS: naming, structure, comments, tests next to the code they cover, small
reusable functions, one function called several times instead of copied blocks.}}

## Logging

- **Run log:** one line per meaningful action in `dev/RUN_LOG.md`. Append only.
- **Decisions:** a choice between real alternatives gets a record in `dev/decisions/`,
  added to the index.
- **Epic files:** each epic has one file, `dev/handoffs/epic-N.md`.

## Git

- One branch per epic, named in `PLAN.md`, each starting from the previous epic's branch.
- Small commits: `<type>(epic-N): <what changed>`, where type is `feat`, `fix`, `docs`,
  `test` or `chore`.
- One pull request per epic, opened by the orchestrator, left open for {{OWNER_NAME}}.
