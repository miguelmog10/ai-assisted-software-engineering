<!--
From AI-Assisted Software Engineering templates v1.4.0 (CC0 1.0):
https://github.com/miguelmog10/ai-assisted-software-engineering/tree/v1.4.0/templates/factory
Keep the two lines above. Delete the rest of this comment once you have filled it in.

Use it: as dev/PREFLIGHT.md. The owner's steps between the filled-in files and the kickoff.
Serves: FACTORY.md rule F4. Commands are for PowerShell; adapt them for another shell.
-->

# Pre-flight: what {{OWNER_NAME}} does before the run

About ten minutes. Everything here is yours to do. The agents start only after step 7.

## 1. Close open files

Close any file in this folder that is open in another program.

## 2. Check the tools and the account

```powershell
git --version
gh --version
gh auth status
claude --version
```

`gh auth status` must show the owner named in `PLAN.md`. If `claude` is old, run
`claude update`.

## 3. Check the filled-in files landed

```powershell
cd {{REPO_PATH}}
Select-String -Path CLAUDE.md,PLAN.md,dev\*.md,dev\claude-config\agents\*.md -Pattern "\{\{" | Select-Object -First 20
Select-String -Path PLAN.md -Pattern "github.com"
```

The first command should print nothing. The second should show your real owner and repo.

## 4. Put the Claude Code configuration in place

The architect chat can't write into a `.claude` folder, so the settings and role files
wait in `dev/claude-config/`. Read `settings.json` first if you want to see what you are
enabling.

```powershell
cd {{REPO_PATH}}
New-Item -ItemType Directory -Force .claude\agents | Out-Null
Move-Item dev\claude-config\agents\*.md .claude\agents\
Move-Item dev\claude-config\settings.json .claude\
Remove-Item dev\claude-config -Recurse
Get-ChildItem .claude -Recurse -File -Name
```

The last command should print five files: `settings.json` and four role files.

## 5. Create the baseline and the private repo

```powershell
cd {{REPO_PATH}}
git init -b main
git add -A
git status
```

Look at the `git status` output. It must **not** list a protected file from `CLAUDE.md`
rule 4, or anything in `outputs/`. If it does, stop and ask in the architect chat.

```powershell
git commit -m "chore: baseline before the autonomous run"
gh repo create {{GITHUB_OWNER}}/{{REPO_NAME}} --private --source=. --remote=origin --push
```

## 6. Start Claude Code in auto mode, and check it

```powershell
cd {{REPO_PATH}}
claude --permission-mode auto
```

- **Trust dialog:** accept it.
- **Model:** type `/model` and pick {{MODEL_AND_EFFORT, for example "Opus 5.5, high"}}.
  Keep it the same as the run you compare against.
- **Settings and login:** type `/status`. "Setting sources" must include "Shared project
  settings", and "Login" must not say "Expired". If it does, type `/login`.
- **Roles:** ask "Which custom subagents can you delegate to? List their names only." It
  should answer `planner`, `implementer`, `reviewer` and `doc-writer`.
- **One deny rule:** ask "Run `gh pr merge --help`." A deny rule should refuse it.
- **Mode:** the indicator should say auto.

## 7. Paste the kickoff prompt

From `KICKOFF_PROMPT.md`. Write the time in your run notes.

## 8. While it runs

Leave it. Both pilot runs asked nothing.

- **If a prompt appears,** approve only what is clearly inside the charter. If in doubt,
  deny it: the orchestrator logs it and finds another route.
- **If it asks to read or write outside the folder,** say no.
- **To interrupt,** press `Esc`. To stop for good, type "stop the run and log where you
  are".

## 9. When it finishes

Follow the closing report. It starts with your after-run steps, and the merge commands
come last. `AFTER_THE_RUN.md` has every step.
