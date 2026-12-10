<!--
From AI-Assisted Software Engineering templates v1.4.0 (CC0 1.0):
https://github.com/miguelmog10/ai-assisted-software-engineering/tree/v1.4.0/templates/factory
-->

# claude-config: the files you move into `.claude/`

A chat session can't write into a `.claude` folder on your computer, so these files wait
in `dev/claude-config/` until pre-flight step 4 moves them.

## settings.json

- **The off-limits line.** Replace `{{OFF_LIMITS_PATH_OR_DELETE_THIS_LINE}}` with a folder
  the agents must never edit (written like `//d/git/other-repo`), or delete the whole
  line. JSON allows no comments, so the blank sits in the rule itself.
- **The allow rules.** The last five assume a Node project with npm and Playwright.
  Change them for another stack. Allow rules only save prompts; auto mode works without
  them.
- **The deny rules.** Leave them as they are. They block merging, pushing to `main`,
  force-pushing, history rewrites, publishing, repo changes on GitHub and edits to the
  guardrail files. They hold in every mode, for every agent.
- **`CLAUDE_CODE_FORK_SUBAGENT=0`** makes the main session wait for each agent's result,
  so the roles run one after another.

## The four role files

| File | Role | Turn ceiling (`maxTurns`) |
|---|---|---|
| `agents/planner.md` | Plans the epic and writes its locked acceptance tests | 40 |
| `agents/implementer.md` | Builds the epic; a fresh one for each fix round | 150 |
| `agents/reviewer.md` | Fresh review of each round; edits nothing | 60 |
| `agents/doc-writer.md` | User docs and What's New after approval | 40 |

The ceilings come from the pilot runs' tool calls per agent, with room to spare. Tune them
from your own logs. Fill in `{{PROJECT_NAME}}`, `{{DELIVERABLE}}` and the list of common
mistakes in the reviewer file.

Deny rules match the command text an agent writes, so they stop the usual form of a
command, not every possible spelling. The written rules, auto mode's own checks and your
review are the other layers.
