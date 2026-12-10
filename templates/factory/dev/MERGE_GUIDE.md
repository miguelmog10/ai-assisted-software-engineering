<!--
From AI-Assisted Software Engineering templates v1.4.0 (CC0 1.0):
https://github.com/miguelmog10/ai-assisted-software-engineering/tree/v1.4.0/templates/factory
Keep the two lines above. Delete the rest of this comment once you have filled it in.

Use it: as dev/MERGE_GUIDE.md. Serves: FACTORY.md rule F17.
-->

# Merge guide: stacked pull requests

For {{OWNER_NAME}}, after the review. Agents never run these commands.

## Why this needs care

Each pull request is based on the previous epic's branch, not on `main`. Merged as it is,
it lands in that epic branch, and `main` never gets it. That happened in pilot run 1: two
pull requests merged into an epic branch, and a seventh was needed to fix it.

The safe pattern: lowest epic first, point each pull request at `main` just before
merging it, and keep every branch until all of them are merged.

## Steps

1. See what is open and what each one is based on:

   ```powershell
   gh pr list --state open --json number,title,baseRefName,headRefName
   ```

2. For each pull request, lowest epic first. Replace `N` with its number.

   ```powershell
   gh pr edit N --base main
   gh pr view N --json baseRefName,mergeable,state
   gh pr merge N --merge
   ```

   - The second command must show `"baseRefName":"main"` and `"mergeable":"MERGEABLE"`
     before you run the third. If it says `UNKNOWN`, wait a few seconds and run it again.
   - Use `--merge`. Do not squash: squashing rewrites the commits the next branch is built
     on, and the next pull request will show conflicts.
   - Do not add `--delete-branch`.

3. When every pull request shows as merged:

   ```powershell
   git switch main
   git pull
   git log --oneline -5
   gh pr list --state open
   ```

   The last command should list nothing.

4. Only now delete the epic branches, if you want to:

   ```powershell
   git push origin --delete epic-0-setup
   ```

## If something goes wrong

- **A pull request merged into an epic branch.** Nothing is lost. Open one new pull
  request from the highest epic branch into `main` and merge it with `--merge`.
- **"Not mergeable" after changing the base.** An earlier pull request was probably
  squashed or skipped. Stop and ask before forcing anything.
- **A blocked or failed epic.** Merge the epics before it as usual. Leave the blocked or
  failed one open: its branch and failure report are where the next run starts.
