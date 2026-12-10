# Claude Code

- **Last checked:** 2026-12-09, against two autonomous pilot runs (Claude Code 2.1.330 and 2.1.334) and the [Claude Code docs](https://code.claude.com/docs/en/overview).
- **Used on:** the two [factory pilot runs](../experiments/pilot-runs.md), November and December 2026.

## Instruction files: AGENTS.md and CLAUDE.md

The playbook asks every project to keep its rules in `AGENTS.md`. Here is how Claude Code finds it.

- **Claude Code reads `AGENTS.md` on its own**, from version 2.1.277, when the repo has no `CLAUDE.md`. No import, symlink or setting needed.
- **Any `CLAUDE.md` turns that off by default.** That includes `.claude/CLAUDE.md` and a personal, uncommitted `CLAUDE.local.md`, in the working folder or any folder above it. One contributor's local file can silently stop Claude from reading the team's `AGENTS.md`.
- **Some sessions can't read `AGENTS.md` directly**, for example older versions or some cloud providers.
- **The robust option is a committed `CLAUDE.md` that imports `AGENTS.md`:**

  ```
  @AGENTS.md
  ```

  The import works in every session, never loads `AGENTS.md` twice, and survives a contributor's `CLAUDE.local.md`. Claude-specific settings can go below the import. Rules stay in `AGENTS.md`.
- **Don't write "read AGENTS.md" in words.** Claude sees the file only if it decides to open it. Use the `@` import instead.
- **In the pilot runs the rules lived in `CLAUDE.md` directly,** and the main session and every subagent loaded it. The factory templates keep that tested layout.

## Long autonomous runs

Observed in the pilot runs, unless marked "from the docs".

- **Auto mode** (`claude --permission-mode auto`) ran 3 h 18 min and 2 h 48 min with no prompt to me. It approved 1,025 actions in pilot 1 and blocked 2, both correctly. Only the person starting the session can turn it on; a file in the repo can't.
- **Deny rules** in `.claude/settings.json` apply to every mode and every subagent. None fired during either run, so the pre-flight now asks the session to run a denied command once, to see it refused.
- **Subagents** in `.claude/agents/` start with a fresh context and load `CLAUDE.md`, but not the main conversation. Every delegation has to name the epic, the branch and the files.
- **`CLAUDE_CODE_FORK_SUBAGENT=0`** in the settings made the main session wait for each subagent, so the roles ran one after another.
- **Messaging a finished subagent** (`SendMessage`) was a deferred tool in pilot 2 and was never used. The orchestrator started fresh agents for the fix rounds instead, which turned out cheaper.
- **The temp folder.** Tools offer a temp folder outside the repo by default. In pilot 1, 311 tool calls used it, against a written rule. A git-ignored `.scratch/` folder inside the repo, named in the rules, brought that to zero.
- **Editing a large notebook.** The notebook editing tool stopped working once the file grew. A small script that changes one named part at a time worked.
- **Turn ceilings** (from the docs): `maxTurns` in a subagent's definition caps its turns, and output that hits the cap is marked partial. The factory templates use it; the pilots did not.
- **Other options for long runs** (from the docs, not tried yet): `/goal` checks a stated condition after every turn; hooks can run a check before a role may finish; saved workflow scripts in `.claude/workflows/` make a sequence of agents reproducible. Workflows and `/goal` pause at a usage limit in an interactive session, but fail in `claude -p` or background sessions. Agent teams are experimental and off by default.

## Saving the evidence

- **Logs** live in your user profile under `.claude/projects/`, in a folder named after the repo path, with one log per subagent. Claude Code deletes old sessions after about 30 days, so copy them the day of the run.
- **Close the session first.** Claude Code writes its own cost record into the session file only when the session closes. Order: `/export` the transcript, `/exit`, then copy the folder. In pilot 2 the first copy, taken with the session open, had no cost record.
- **Costs on a subscription.** There are no per-pull-request credits, so the pilots measured tokens from the logs and priced them at API list prices. It shows scale, not a bill. The parsed totals matched Claude Code's own record within 0.8% and 0.7%. In pilot 1, 96% of what the models took in was re-reading their own context, so cost followed context size.

## Answers to the Kitchen Books questions

- **Plan mode and rule 1.** Not tested: the pilots ran without plan mode. In a factory run, the planner agent writes the plan into the epic file instead.
- **Rule 4 inside one tool.** Inside the run, agents edit the repo directly and the reviewer reads the repo itself. Rule 4 still mattered before the run: a correction from the chat never reached the disk in pilot 1. In pilot 2 the chat read all 39 files back, and all matched.
- **Rule 8 on a subscription.** Tokens from the logs, priced at list prices, plus the owner's minutes from notes. See "Costs on a subscription" above.
- **Rule 11 inside one tool.** Separate Claude contexts caught real problems: 11 blocking findings over two runs, each one real.
