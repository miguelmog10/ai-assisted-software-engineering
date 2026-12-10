<!--
From AI-Assisted Software Engineering templates v1.4.0 (CC0 1.0):
https://github.com/miguelmog10/ai-assisted-software-engineering/tree/v1.4.0/templates/factory
Keep the two lines above. Delete the rest of this comment once you have filled it in.

Use it: as PLAN.md at the project root, written by the architect chat with the owner.
Serves: FACTORY.md rules F3, F9, F12, F16.
-->

# PLAN: {{PROJECT_NAME}}

{{TWO_SENTENCES: what is being built, for whom, and from what inputs.}}

Product brief: {{BRIEF_LOCATION}}. Rules for all agents: `CLAUDE.md`. How the run is
organized: `dev/RUN_CHARTER.md`.

## Acceptance map

What gets accepted, and which epic covers it. Copy the rows from the brief.

| Criterion | Priority | Epic | Acceptance test |
|---|---|---|---|
| {{criterion}} | {{must, should}} | {{N}} | {{test file, written by the planner}} |

**Health check of the main result.** {{HEALTH_CHECK: one check that the product works as
intended beyond its unit tests, with a threshold. For an app: "a user can complete the
main flow, start to finish, in the running app". Name the epic that adds it. From then
on, every review runs it.}}

**Numeric rules.** Write every rule that decides something (a limit, a threshold, a
stop rule) as a formula with one worked example, so it has only one reading.

## Acceptance tests

- The planner of each epic writes its acceptance tests in
  `{{ACCEPTANCE_TEST_FOLDER}}/epic-N/` before any product code, runs them to see them
  fail, and commits them as `test(epic-N): acceptance tests (locked)`.
- The implementer never edits them. The reviewer checks they are unchanged since that
  commit, and runs them.
- For anything with a user interface, at least one test drives the running app through
  its main flow ({{for example Playwright}}).
- A test that turns out to be wrong is a blocking finding. A fresh planner fixes it in a
  new locked commit, logged as a deviation.

## Size budget

A limit, not a target. Over budget is a blocking finding. Set the numbers before the
run; a good starting point is the size of a strong hand-built version of the same thing.

| Part | Limit |
|---|---|
| {{for example "Source files added per epic"}} | {{number}} |
| {{for example "User docs, words per epic"}} | {{number}} |
| What's New entry | {{for example 120}} words |
| {{other}} | {{number}} |

_For reference: with no budget, pilot run 1 delivered 15,803 words of prose, and the owner
kept 6,386. With a budget, pilot run 2 delivered 1,998 under a limit of 3,500._

## Stop rules

| Rule | Value |
|---|---|
| Turn ceiling per role (in each role file's `maxTurns`) | planner {{40}}, implementer {{150}}, reviewer {{60}}, doc writer {{40}} |
| Same failure, same command, in a row | 3, then the attempt ends |
| Fix rounds per epic | 2 at most |
| Wall-clock ceiling for the run | {{for example "2 times the architect's estimate"}}, checked at every epic boundary |
| Real calls to paid services | {{"none", or what, how many and the budget}} |

_The turn ceilings above come from the pilot runs' tool-call counts per agent, with room
to spare. Tune them from your own logs._

## User docs

{{DOCS: where user docs live (for example `docs/`), how they are built, and the What's
New file. If there are none, write "none" and leave out the doc writer.}}

## Branches and pull requests (stacked)

| Epic | Branch | Pull request base |
|---|---|---|
| 0 | `epic-0-setup` | `main` |
| 1 | `epic-1-{{slug}}` | `epic-0-setup` |
| ... | ... | the previous epic's branch |
| {{N_LAST}} | `epic-{{N_LAST}}-review-package` | the previous epic's branch |

Remote: `https://github.com/{{GITHUB_OWNER}}/{{REPO_NAME}}` (private, created by
{{OWNER_NAME}} in pre-flight). Agents never merge and never push to `main`.

---

## Epic 0: Setup

Goal: a clean repo, a working environment, verified commands, and a skeleton that runs.

- [ ] Confirm the baseline commit on `main` and the `origin` remote. If either is
      missing, stop (see the charter's stop rules).
- [ ] Check `.gitignore` covers `.scratch/`, `outputs/` and any protected files.
- [ ] Install dependencies into the project and pin exact versions.
- [ ] **Verify the commands and write `dev/ENVIRONMENT.md`:** install, build, start the
      app, run the unit tests, run the acceptance tests, count the size budget. Run each
      once and record the result and the run time.
- [ ] A skeleton that builds and starts.
- [ ] `README.md`: what the project is, the folder layout, and how to run it. Setup starts
      with installing into the project only.

Acceptance criteria:

- Every command in `dev/ENVIRONMENT.md` ran here and worked.
- `git ls-files` shows no protected file.

## Epic N: {{name}}

Goal: {{one sentence}}.

- [ ] {{step}}

Acceptance criteria (each becomes a locked test where it can):

- {{what a test or the reviewer can check}}
- Within the size budget for this part.

Fallback if blocked: {{what to do instead, or "none: the epic ends as Blocked: question"}}.

_Guide from the pilot runs: an epic took 16 to 45 minutes. Keep each epic small enough to
review in one pass._

## Epic {{N_LAST}}: Review package

Goal: everything {{OWNER_NAME}} needs to review and merge in one sitting.

- [ ] A full pass: conventions, size budget, no references to the run's record inside the
      product or its docs.
- [ ] A clean build and every acceptance test, from scratch.
- [ ] `dev/FINAL_SUMMARY.md`: what was built, the pull requests in merge order, the
      decision records, each epic's end state, what failed or was skipped, time per epic
      from the run log, and open issues.
- [ ] The Evidence column of `dev/HUMAN_REVIEW_CHECKLIST.md`.

Acceptance criteria:

- Every claim in `dev/FINAL_SUMMARY.md` can be traced to the run log, a commit or a pull
  request.
