<!--
From AI-Assisted Software Engineering templates v1.4.0 (CC0 1.0):
https://github.com/miguelmog10/ai-assisted-software-engineering/tree/v1.4.0/templates/factory
-->

# After the run: from the closing report to the next run

The run ends when the orchestrator prints its closing report. These steps save the
evidence before anything changes. Commands are for PowerShell, from the project folder.

## Part 1: the same day (about 10 minutes)

Do these before you merge or edit anything.

1. **Note the end time** in `outputs/MY_RUN_NOTES.md`, and whether auto mode asked you
   anything.
2. **Save the transcript, then close the session.** In Claude Code, type `/export` and
   save to `outputs/session-transcript.txt`. Then type `/exit`. Claude Code writes its own
   cost record into the session file only when the session closes.
3. **Copy the session logs.** Claude Code deletes old sessions after about 30 days.

   ```powershell
   $p = Get-ChildItem "$env:USERPROFILE\.claude\projects" -Directory | Where-Object Name -like "*<project>*" | Select-Object -First 1
   New-Item -ItemType Directory -Force outputs\logs | Out-Null
   Copy-Item "$($p.FullName)\*" outputs\logs\ -Recurse -Force
   Get-ChildItem outputs\logs
   ```

   You should see at least one `.jsonl` file and a folder with the same name, holding one
   log per agent. A later session in the same project (a follow-up epic) goes in its own
   folder, copied after it closes.
4. **Keep a copy of the product exactly as the agents left it,** in `outputs/snapshots/`:
   a zip of the repo, or the commit of the last epic branch written in your notes.

## Part 2: review, merge, release (your own pace)

Write your minutes in the notes after each step.

5. **Read `dev/FINAL_SUMMARY.md`,** then work through `dev/HUMAN_REVIEW_CHECKLIST.md`.
6. **Independent review in a fresh chat,** before you edit. Ask it to read the summary,
   the epic files and the product, and to save everything it writes in `outputs/review/`
   with "independent" in each file name.
7. **Anything big becomes a follow-up epic,** planned and run the same way. In pilot run 2
   this turned the run's failure into its best result.
8. **A blocked or failed epic:** start from its failure report. Answer the question or
   decide the next step with the architect, then run the epic again from its branch.
9. **Merge** with `dev/MERGE_GUIDE.md`, using the commands at the end of the closing
   report.
10. **Finish your notes,** including "After the run".

## Part 3: the retrospective (about an hour)

11. Open the architect chat for this project and paste `RETROSPECTIVE_PROMPT.md`.
12. Decide the next run's one change with the architect.
13. Bring the lessons back to the framework: what held, what failed, what the next run
    tests. A lesson becomes a rule in `FACTORY.md` only once a run shows it.
