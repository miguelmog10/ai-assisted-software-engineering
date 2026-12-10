<!--
From AI-Assisted Software Engineering templates v1.4.0 (CC0 1.0):
https://github.com/miguelmog10/ai-assisted-software-engineering/tree/v1.4.0/templates/factory
Keep the two lines above. Delete the rest of this comment once you have filled it in.

Use it: as dev/RUN_LOG.md. Serves: FACTORY.md rules F6 and F19, playbook rule 7.
-->

# Run log

Append-only timeline of the {{PROJECT_NAME}} run. One line per meaningful action: a
delegation, a verdict, an install, a build, a test run, a push, a pull request, a failure,
a blocked action, an end state. Never edit or delete earlier lines. If one was wrong, add
a new line that corrects it.

- **Who:** `orchestrator`, `planner`, `implementer`, `reviewer`, `doc-writer`, or
  `{{OWNER_NAME}}`.
- **Result:** `ok`, `failed`, `blocked`, `skipped`, with a few words of detail.
- **Reference:** commit, pull request, decision record or file.

Take the time from the system clock (`date "+%Y-%m-%d %H:%M"`), not from memory.

Also log, once each when it happens: a switch to the script fallback for editing, any tool
call that touched a folder outside the repo, any action auto mode blocked, and any turn
ceiling reached.

| Time | Epic | Who | Action | Result | Reference |
|---|---|---|---|---|---|
| {{DATE TIME}} | Pre-run | {{OWNER_NAME}} and the architect chat | Scope and decisions | ok | `dev/decisions/` |
| {{DATE TIME}} | Pre-run | Architect chat | Wrote the rules, plan, charter and pre-flight into the folder, and read them back | ok: nothing executed | `CLAUDE.md`, `PLAN.md`, `dev/` |
