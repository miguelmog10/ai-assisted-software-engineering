<!--
From AI-Assisted Software Engineering templates v1.4.0 (CC0 1.0):
https://github.com/miguelmog10/ai-assisted-software-engineering/tree/v1.4.0/templates/factory
Keep the two lines above. Delete the rest of this comment once you have filled it in.

Use it: as dev/RUN_CHARTER.md, for the orchestrator. Read-only for agents.
Serves: FACTORY.md rules F5, F10 to F14, F17, F18.
-->

# Run charter: autonomous {{PROJECT_NAME}}

Prepared on {{DATE}} by {{OWNER_NAME}} and the architect chat, before any autonomous work.
This file is for the main Claude Code session, the orchestrator. `CLAUDE.md` holds the
rules that bind every agent; this file says how the run is organized.

## 1. Purpose and scope

Build {{DELIVERABLE}} end to end, autonomously, with a complete record of what was done
and why. {{OWNER_NAME}} reviews at the end, with `dev/HUMAN_REVIEW_CHECKLIST.md`.

In scope: everything in `PLAN.md`, Epics 0 to {{N_LAST}}.
Out of scope: merging, deploying, publishing or sending anything, filling in personal
details, changing the guardrails, anything outside this repo.

Keep the scope tight: meet the acceptance map, stay inside the size budget, and stop.

## 2. Roles

| Role | Who | Does | Does not |
|---|---|---|---|
| Orchestrator | The main session | Owns the sequence. Creates branches, delegates, records verdicts, pushes branches, opens pull requests, keeps the run log and the decision index, checks the ceilings, decides each epic's end state. | Do the other roles' work, except trivial fixes of a line or two. |
| Planner | `planner`, a fresh agent per epic | Writes the epic's plan and its acceptance tests, runs the tests to see them fail, commits them. | Write product code. |
| Implementer | `implementer`, a fresh agent for the work and for each fix round | Builds the epic, runs it, commits, writes decision records for real choices. | Edit locked tests, push, open pull requests, review its own work. |
| Reviewer | `reviewer`, a fresh agent per review round | Checks the epic against the spec, the decisions and the locked tests, runs everything from a clean start, returns a verdict. | Edit any file. |
| Doc writer | `doc-writer`, a fresh agent after approval | Updates the user docs linked to the changes and writes the What's New entry. | Touch code, tests or decision records. |
| Owner | {{OWNER_NAME}} | Reviews, merges, releases after the run. | Take part during the run. |

Subagents start with a fresh context. They see `CLAUDE.md` but not this conversation, so
every delegation names the epic, the branch, the epic file and anything else it needs.

## 3. The epic loop

Run the epics in order. For each epic N:

1. **Branch.** Create the epic branch from the previous epic's branch (`main` for Epic 0).
   Create `dev/handoffs/epic-N.md` from `dev/handoffs/TEMPLATE.md`. Note the time. Log it.
2. **Plan.** Delegate to `planner`. Check that the plan covers every acceptance criterion
   of the epic, and that the locked tests are committed and fail as expected. Record the
   commit of the locked tests in the epic file.
3. **Implement.** Delegate to a fresh `implementer` with the plan and the epic file.
4. **Review.** Delegate to a fresh `reviewer`. Give it the epic, the branch, the epic file
   and the commit of the locked tests. Do not give it the implementer's report as fact.
   Paste the verdict into the epic file and commit it.
5. **Fix loop.** If the verdict is "changes requested", start a fresh `implementer` with
   only the findings, the branch and the epic file. Then a fresh `reviewer` again. At most
   two fix rounds. Findings left after that go under "Open issues".
6. **Docs.** If `PLAN.md` names user docs, delegate to a fresh `doc-writer` with the epic,
   the branch, the approved verdict and the base commit. Then check: the docs stay within
   the budget, and they cite no decision record, run log or agent.
7. **End state.** Decide it with section 5 and write it in the epic file.
8. **Publish.** Push the epic branch. Open a pull request with the previous epic's branch
   as its base. Title: `Epic N: <name>`. Body: the epic file's summary, each acceptance
   criterion with pass or fail, the end state and open issues. Post the verdicts as a
   comment. Never merge.
9. **Hand off.** Fill in "Handoff to the next epic". Log the epic as closed. Check the
   wall-clock ceiling before starting the next one.

One subagent at a time. Wait for each report before the next step. No parallel epics.

## 4. Deciding without a human

Nobody answers questions during the run.

- **Unclear spec:** take the most reasonable reading, write a decision record with the
  alternative, and carry on.
- **Conflict with an accepted decision record:** do not work around it. The epic ends as
  "Blocked: question".
- **A permission prompt or an auto-mode block:** do not look for a way around it. Log it,
  take another route inside the rules, or mark the step blocked.
- **The same error three times** (an install, a command, a test): stop retrying, log the
  exact error, try the fallback in `PLAN.md`, or mark the step blocked.

## 5. End states

Every epic ends in exactly one of these.

| End state | When | What you do |
|---|---|---|
| Done | Locked tests pass, the reviewer approves | Publish, hand off, go on |
| Done with issues | Approved after the fix rounds, with findings left as open issues | Publish, list the issues, go on |
| Blocked: question | A decision the plan and the decision records can't answer, or a conflict with an accepted record | Commit the work so far, write the question with two or three options, publish, stop the run |
| Failed: no progress | The same failure three times, or a role hit its turn ceiling without passing | Commit the work so far, write the failure report, publish, stop the run |
| Failed: budget | The wall-clock ceiling is reached | Commit the work so far, write the failure report with the time spent, publish, stop the run |

Epics build on each other, so a blocked or failed epic stops the run. Nothing is thrown
away: the work stays on its branch, and the pull request says so in its title
(`Epic N (blocked): <name>` or `Epic N (failed): <name>`).

The **failure report** goes in the epic file and in `dev/FINAL_SUMMARY.md`: the last
commit where the tests passed, the branch, which tests pass and which fail, what was
tried, the suspected cause, and the exact next step. Write it so the next session can
start from it without reading the logs.

## 6. Stop the run

Stop, write what happened in `dev/RUN_LOG.md` and `dev/FINAL_SUMMARY.md`, and print the
closing report when:

- an epic ends as blocked or failed (section 5);
- the repo has no baseline commit or no `origin` remote at the start;
- the `planner`, `implementer` or `reviewer` subagents are missing, or
  `.claude/settings.json` is missing;
- the remote does not match the one in `PLAN.md` and you can't tell which is right;
- continuing would need breaking a hard rule in `CLAUDE.md`;
- a protected file was pushed by mistake (do not rewrite history: report it);
- two epics in a row end as "Done with issues" with blocking findings left open.

A single blocked step inside an epic is not a reason to stop. Finish what can be finished
and record the gap.

## 7. The record

- `dev/RUN_LOG.md` is the timeline: one line per delegation, verdict, push, pull request,
  failure and end state.
- `dev/decisions/` holds the reasons.
- `dev/handoffs/` holds one file per epic.
- Commits and pull requests are the evidence. Keep them small and readable.

## 8. Closing report

After the last epic, or when the run stops, print the closing report in this order:

1. **The after-run steps for {{OWNER_NAME}}, before anything else:** (1) `/export` the
   transcript, then `/exit`, then copy the session logs, as `AFTER_THE_RUN.md` says;
   (2) read `dev/FINAL_SUMMARY.md`; (3) work through `dev/HUMAN_REVIEW_CHECKLIST.md`;
   (4) get the independent review; (5) merge.
2. Each epic's end state, and the pull request links in merge order.
3. Anything blocked, failed or skipped, and the open issues.
4. The size of the deliverable against the budget.
5. The first three things {{OWNER_NAME}} should look at.
6. Last, under the heading "Step 5, merge: run these only after steps 1 to 4", the exact
   merge commands from `dev/MERGE_GUIDE.md` with the real pull request numbers. Do not
   run them.

Check every count in the report against the epic files before printing it. Then stop.
