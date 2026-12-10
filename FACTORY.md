# Software Factory

**How I run AI agents for hours, with a human at the pass**\
*Version 1.0, December 2026.*

The [principles](PRINCIPLES.md) explain why I cook the way I do. The [playbook](PLAYBOOK.md) is my kitchen routine for one dish at a time, with a helper beside me. This document is about running a whole service.

A restaurant kitchen at dinner time doesn't wait for the chef to approve every plate as it's cooked. The menu is set in the afternoon. Each station knows its recipes. Cooks work without stopping, and every plate crosses the pass, where someone who didn't cook it checks it before it reaches a guest. The chef designs the menu and judges the service. The chef doesn't stir every pot.

That is the shift I've been testing with AI agents. In my first projects I was the human between every handoff: I approved each plan, read each change and passed each file along. It worked, and it taught me a lot, but I became the bottleneck. Now I plan the work with one agent, write everything into the repo, and let a team of agents build a whole set of epics on their own. I review at the end, at the pass.

I call this setup a software factory. The word is borrowed: several teams published their own factories in 2026, and mine has the same basic shape. What I add is the way I've been building it: small, measured runs, an honest retrospective after each one, and lessons folded back into a versioned framework.

[Jump to the rules](#the-rules)

## What this is, and what it isn't yet

- **It sits on top of the principles and the playbook.** The principles say why. The playbook says how to work with agents one handoff at a time. This document says how a long autonomous run is organized: who does what, what passes between them, where the checks are, and what happens when something goes wrong.
- **It is a specification, not a story.** Each rule says what must be true. The [factory templates](templates/factory/) show one way to do it with Claude Code. How a specific tool behaves lives in [field notes](field-notes/claude-code.md).
- **Its evidence is two pilot runs.** I ran them in November and December 2026 on private work, so they have no case study. I publish the process data only: counts, times, costs and lessons. They are recorded in [experiments/](experiments/). The plant app, the next run, is meant to be the first full case study.
- **It is small on purpose.** Two runs are a small sample on similar work. Every rule says how much evidence it has.

## How to read the rules

- **Must** means the rule always holds in a factory run. **Should** means follow it unless you have a reason, and write the reason down.
- **Status** says how much evidence the rule has:
  - **Tested twice:** used in both pilot runs, with the numbers in [experiments/](experiments/pilot-runs.md).
  - **Tested once:** used in one pilot run.
  - **From a failure:** a pilot run failed in a way this rule would have caught. The rule itself is not tested yet.
  - **Published practice:** other teams report it works. Not tested here yet.
  - **Not yet tested:** my own idea. It stays labeled until a run shows it.
- Each rule names the principle it serves (P1 to P16).

## The factory at a glance

```mermaid
flowchart TD
    OW["Owner"] -->|"scopes the work"| MC

    subgraph before["1. Before the run"]
        MC["Main chat: the architect"] --> REPO[("Repo: rules, plan, charter, decisions")]
    end

    REPO -->|"pre-flight and kickoff, by the owner"| OR

    subgraph run["2. The run: one orchestrator, epics in order"]
        OR["Orchestrator"] --> PL["Planner: plan and locked acceptance tests"]
        PL --> IM["Implementer: a fresh agent"]
        IM --> RV{"Fresh reviewer: diff, spec, decisions, tests"}
        RV -->|"changes requested: a fresh implementer, two rounds at most"| IM
        RV -->|"approved"| DW["Doc writer: linked docs and What's New"]
        DW --> PR["One pull request per epic"]
        PR --> ES{"End state"}
        ES -->|"done: next epic"| OR
    end

    ES -->|"last epic done"| CR["Closing report"]
    ES -->|"blocked or failed: work stays on the branch, report written"| CR

    subgraph after["3. After the run, at the pass"]
        CR --> IR["Owner's review, and an independent review in a fresh chat"]
        IR -->|"anything big"| FE["Follow-up epic"]
        IR --> MG["Merge, measure, retrospective"]
    end

    MG -->|"one change for the next run"| MC
```

## Roles

| Role | Who | Does | Does not |
|---|---|---|---|
| Owner | A person (me) | Sets the goal with the architect. Approves the plan before the run. Runs the pre-flight and the kickoff. Reviews, merges and releases at the end. | Take part during the run. |
| Architect | A chat session with the most capable model | Scopes the work with the owner. Writes the rules, plan, charter, decision records and kickoff prompt into the repo. After the run, helps with the retrospective. | Run anything, or talk to the orchestrator. Everything between them goes through the repo and the owner. |
| Orchestrator | The main Claude Code session | Runs the epics in order. Creates branches, delegates, records verdicts, opens pull requests, keeps the run log, decides when to stop. | Do the planner's, implementer's or reviewer's work. |
| Planner | A fresh agent per epic | Turns one epic into a short plan, and writes the epic's acceptance tests before any code exists. | Write the product code. |
| Implementer | A fresh agent per epic, and a new one for each fix round | Builds the epic, runs it, commits on the epic branch, writes decision records for real choices. | Edit the acceptance tests, push, open pull requests, or review its own work. |
| Reviewer | A fresh agent per epic, with no part in the work | Checks the epic against the spec, the decisions and the locked tests, runs everything from a clean start, and returns a verdict. | Edit any file. |
| Doc writer | A fresh agent, after the review approves | Updates the user docs linked to the changed code, and writes the epic's What's New entry. | Touch code, tests or decision records. |
| Integrator | Planned for parallel epics only | Merges parallel branches one at a time and runs the full test suite after each. | Fix a failing branch itself. |

The architect and the orchestrator never talked in either pilot run. That was by design, and it worked: the repo carried everything.

## The rules

### Before the run

#### F1. Plan the run in a separate chat, and write it all into the repo

**Must.** Tested twice. P1, P8.

The owner and the architect scope the work in a chat: what the deliverable is, what gets accepted, whether a fully autonomous run makes sense, and how long it should take. The architect then writes the rules file, the plan, the run charter, the decision records and the kickoff prompt into the repo, and reads key files back from disk. The run starts only from those files.

Evidence: both pilot runs started this way and asked the owner nothing during the run. In pilot 1, one correction from the chat never reached the disk, and only the orchestrator's first check caught it. In pilot 2 the chat read every file back, and all 39 matched (playbook rule 4).

#### F2. Decide the risky things before the run, as decision records

**Must.** Tested twice. P1, P4.

At least: which input files are tracked in git, where the repo lives and who can see it, the size budget, the stop rules, and what the agents must never do (merge, push to `main`, submit, fill in personal details). The agents may not reopen these decisions.

#### F3. Plan with a size budget, a health check and rules written as formulas

**Must.** Size budget tested once; health check and formulas from a failure. P11, P12, P15.

- **A size budget** for the deliverable: words of prose per part, a cap on helper functions or files. It is a limit, not a target, and going over it is a blocking finding in review. Pilot 1 had no budget: the agents wrote 15,803 words and 49 functions, and I kept 6,386 words. With a budget, pilot 2 delivered 1,998 words and 15 functions, under limits of 3,500 and 18.
- **A health check of the main result** in every plan, beyond its tests. In pilot 2 the main result quietly failed while every planned check passed. An agent found it only by probing.
- **Every numeric rule as a formula with one worked example.** In pilot 2 a convergence rule had two readings, and the agents had to choose one.

#### F4. Pre-flight before the kickoff

**Must.** Tested twice. P5, P10.

The owner checks the tools and the account, puts the agent configuration in place, makes a baseline commit, creates a private repo, starts the session in its autonomous mode, and confirms that the roles are loaded, a deny rule fires, and the session is logged in. In pilot 2 the login had expired, and only a screenshot caught it.

### During the run

#### F5. One orchestrator, fixed roles, epics in order

**Must.** Tested twice. P6.

One session runs the epics one after another. Each epic gets fresh agents, and only one agent writes at a time. Fixed roles are also what published factories settled on in 2026: the order of roles is fixed, and each agent decides how to do its own part.

Evidence: pilot 1 used 19 agents over six epics in 3 h 18 min, and pilot 2 used 27 in 2 h 48 min. The roles stayed in their lanes: the reviewers edited nothing, and the planners edited only plans.

#### F6. The repo is the only shared memory

**Must.** Tested twice. P8.

Agents share no conversation. What one learns reaches the next only through files: the rules file, the plan, the charter, one file per epic, an append-only run log and decision records. Every delegation names the epic, the branch and the epic file.

#### F7. Guardrails in three layers

**Must.** Tested twice. P5, P10.

1. **Written hard rules,** read by every agent: stay inside the repo, never merge or push to `main`, never rewrite history, never edit the guardrail files, never submit or send anything, no secrets, be honest in the log.
2. **Deny rules** in the tool's settings for the same actions.
3. **An autonomous mode with its own safety check** on every action.

Evidence: auto mode approved 1,025 actions in pilot 1 and blocked 2, both correctly. Pilot 2 also had 2 blocks, and no question reached me in either run. No deny rule ever fired during a run, so pre-flight now checks that one does.

#### F8. Verify the commands first, and keep scratch work inside the repo

**Must.** Tested once each, after a failure. P11.

- The first epic runs every command the others will need (install, build, test) and writes the ones that work to one file. Roles point to that file instead of spelling out commands. In pilot 1 a command written in advance picked up the wrong interpreter. In pilot 2 nothing like it happened.
- Temporary files go in a git-ignored scratch folder inside the repo. In pilot 1, 311 of 1,039 tool calls used a temp folder outside the repo, because the tool offers one by default. In pilot 2 there were none.
- When an editing tool stops working on a large file, the fallback is written down in advance: a small script that changes one named part at a time.

#### F9. Acceptance tests are written first, and locked

**Must.** Published practice. Not yet tested here: the plant app run tests it. P9, P11.

The planner writes each epic's acceptance tests before any code exists, runs them to see them fail, and commits them. The implementer may not edit them. The reviewer checks that they are unchanged since that commit and runs them. If a test is wrong, the reviewer says so, and the fix is a new locked commit, recorded as a deviation. For anything with a user interface, at least one test drives the running app through its main flow, as a user would.

Why: in 2026 two independent studies found coding agents gaming tests they could see or edit, and the teams that run agents longest all rely on a check the builder can't change. My own pilot 2 failure was the same lesson: every check the agents wrote passed, and the main result was still wrong.

#### F10. A fresh reviewer at every epic

**Must.** Tested twice. P5.

The reviewer did not plan or build the epic. It reads the changes, the spec, the decision records and the tests, runs the work from a clean start, and returns a fixed-format verdict: approved or changes requested, with blocking and non-blocking findings. It can't edit anything.

Evidence: in both pilots the reviewer sent 4 of 6 epics back, with 11 blocking findings in all, each one real by my reading and the architect's. In pilot 1 none of the seven was a code bug: most were claims the outputs didn't support. Published practice agrees: a reviewer with clean context, reading from the diff, works best.

This replaces my old manual habit, where the planner reviewed its own epic. That planner knows the intent, but it shares the plan's blind spots. If I test it again, it will be as a check of "did we build what the plan said", next to the fresh reviewer, not instead of it.

#### F11. Two fix rounds at most, each by a fresh implementer

**Must.** Limit tested twice; fresh implementer tested once. P6.

When the verdict is "changes requested", a new implementer gets only the findings, the branch and the epic file. Then the reviewer checks again. After two rounds, what remains is listed as open issues. Fixing what a finding asks for means rewriting the weak sentence or line, not adding a new one beside it.

Evidence: pilot 1 sent fix rounds back to the same implementer: 4 rounds, 17 min, $8.94. Pilot 2 started fresh implementers: 4 rounds, 11 min, $2.97. A long context is expensive to carry. Every second review approved in both runs.

#### F12. Stop rules the agents can't talk their way past

**Must.** Partly tested: the run-level stop conditions existed in both pilots and never fired. The ceilings are published practice. P10, P11.

- **A turn ceiling for each role,** set in the agent's configuration, outside the model's reach.
- **No progress:** the same failure three times, or the same install or download error three times, ends the attempt.
- **A wall-clock ceiling for the run,** checked by the orchestrator at every epic boundary.
- **Run-level stops:** a broken hard rule would be needed, the deliverable can't be built at all, a protected file was pushed, or two epics in a row end with unresolved blocking findings.

#### F13. Every epic ends in a named end state

**Must.** Not yet tested: no pilot epic ever failed. P8.

| End state | When | What the run does |
|---|---|---|
| Done | Locked tests pass and the reviewer approves | Publish the pull request and go on |
| Done with issues | Approved after the fix rounds, with findings left as open issues | Publish, list the issues, and go on |
| Blocked: question | A decision the plan and the decision records can't answer, such as a conflict with an accepted decision record | Commit the work so far to the epic branch, write the question with options, and stop the run |
| Failed: no progress | The same failure three times, or a role hits its turn ceiling without passing | Commit the work so far, write a failure report, and stop the run |
| Failed: budget | The run's wall-clock ceiling is reached | Same as above, with the time spent |

Epics build on each other in order, so a blocked or failed epic stops the whole run. Nothing is thrown away: the work stays on its branch.

The failure report goes in the epic file and the run's final summary: the last commit where the tests passed, the branch, which tests pass and fail, what was tried, the suspected cause and the exact next step. It is written once, by the run that failed, so the next session starts from it instead of digging through logs. I found no published guidance on closing a failed epic, so this is my own idea, and it stays labeled until a run uses it.

#### F14. Ambiguity gets a decision record; a conflict gets a question

**Must.** Tested twice for ambiguity. The conflict rule is published practice. P4.

When the spec is unclear, the agent takes the most reasonable reading, writes a decision record with the alternative, and carries on. Both pilots did this many times. But a conflict with an accepted decision record is different: the agent stops with "Blocked: question" instead of building a workaround around it. Other teams report agents defending old decisions with clever compatibility layers. Decision records carry an explicit status: accepted ones bind, proposed ones are context, superseded ones govern nothing.

#### F15. Keep the run's record out of the deliverable

**Must.** Tested once, after a failure. P13.

Decision records, the run log, epic files and the agents themselves are never mentioned in the product or its user docs. The reasons are given in plain words where they matter. The record lives next to the product, not in it. In pilot 1 the deliverable cited decision records 64 times. In pilot 2, zero.

#### F16. A doc writer after each approved epic

**Should.** Not yet tested: the plant app run tests it. P13.

A fresh agent runs after the review approves. It sees only the finished work: the changes, the plan's acceptance criteria and the verdict. It updates only the user docs linked to the changed code and writes the epic's What's New entry: the change since the last epic, filtered to what a user would notice. It has a word budget and a cap on files. When a change looks bigger than that, it reports instead of editing. The orchestrator checks the budget and that no decision record is cited before opening the pull request.

The idea behind it: the user docs are a view of the repo's one source of truth, not a second copy. The repo holds everything (code, decisions, status, logs). The user docs select and arrange what users need, by task. What's New is the user-facing part of what changed in the status since the last epic. One practitioner found that budgets and a hard stop mattered more for a doc agent than drift detection, so the limits come first.

#### F17. One pull request per epic, stacked, and the owner merges

**Must.** Tested twice. P5, P6.

Each epic branch starts from the previous one, so no merge is needed during the run. The orchestrator opens one pull request per epic and never merges. A merge guide tells the owner how to merge stacked pull requests safely: lowest first, base set to `main` each time, merge commits, branches deleted only at the end. In pilot 1 two pull requests merged into an epic branch, and a seventh was needed to fix it. In pilot 2, with the guide, none was.

### After the run

#### F18. The closing report puts the evidence first and the merge last

**Must.** Tested once, after a near miss. P8, P11.

The orchestrator's last message lists, in order: the after-run steps (save the transcript, close the session, copy the logs), the summary and checklist to read, the independent review, and only then the merge commands with real pull request numbers. Every count in the report is checked against the epic files first. In pilot 2 I nearly merged before saving the logs, and the report miscounted the fix rounds.

#### F19. Save the evidence the same day, and measure every run the same way

**Must.** Tested twice. P11.

The session logs are the only full record of cost and time, and the tool deletes old sessions after about a month. Save them right after the run, in a git-ignored folder, after closing the session (the tool writes its cost record only at close). Parse them with the same scripts every time, so runs compare. My parsed totals matched the tool's own cost record within 0.8% in pilot 1 and 0.7% in pilot 2.

The owner keeps short notes as each step ends: minutes spent, what broke, what the review found. In both pilots my own time was about as long as the run itself: 3 h 35 min and 3 h 55 min.

#### F20. The owner reviews at the pass, with a second pair of eyes

**Must.** Tested twice. P5.

The owner reads the final summary, works through a review checklist, and asks for an independent review in a fresh chat before editing anything. Anything big becomes a follow-up epic, planned and run the same way.

Evidence: in pilot 2 the agents reported their main result's failure honestly, kept it as the rules said, and moved on. The independent review turned that report into a follow-up epic. It took 54 minutes, about $11, and turned the run's failure into its best result. This is the architect's high-level review, done after the run.

#### F21. Change one thing per run, and write down why

**Must.** Tested twice. P3, P6.

After each run, a retrospective produces three things: recommendations with evidence, a recipe for the next run, and the one change the next run tests. Fixes for problems the logs prove can go in together. New ideas go one at a time, so their effect can be seen. Changes that act only when something fails (stop rules, end states) barely affect the comparison, so they can come along.

## How the playbook rules change in a factory run

The playbook was written for one handoff at a time, with me in the loop. In a factory run, some of my approvals move to the plan, the reviewer and the pass. This is a deliberate change, not drift.

| Playbook rule | In a factory run |
|---|---|
| 1. Plan first | The planner plans each epic, and the orchestrator checks the plan covers every acceptance criterion. The owner approves the whole plan before the run, not each epic's plan during it. |
| 2. Write decisions down | Unchanged, and more important: decision records are how agents explain choices nobody was there to approve. |
| 3. Commit handoffs to the repo | One file per epic holds the plan, the implementation report, the verdicts and the handoff to the next epic. |
| 4. Verify what another tool wrote | Still needed when a chat writes files into the repo before the run. Inside the run, the reviewer reads the repo itself. |
| 5. Review the changes, not the summary | The reviewer reads the changes and runs the work; the owner reads the summary and checks it against the run log. |
| 6. Update STATUS and the backlog | The epic file and the run log play this role during the run; STATUS and the backlog are updated with the merge. |
| 9. Get the owner's go before a real run | Any real call to a paid service is named and budgeted in the plan before the run. Anything else is "Blocked: question". |
| 11. Review with a second pair of eyes | Twice: a fresh reviewer for every epic, and an independent review at the pass. |

Rules 7, 8 and 10 apply unchanged.

## Scale levels

The factory follows "Scale Deliberately" from the principles. Both pilots ran at what I'd call prototype level for the factory: one deliverable, small data, one machine.

- **Prototype:** planner, implementer and fresh reviewer. Size budget, guardrails, stop rules. Docs as the plan asks.
- **Product:** everything in this document, including locked acceptance tests that drive the running app and the doc writer. Not yet tested: the plant app run is the first.
- **Production:** everything above, plus a security pass at the critical areas, human review of the code where systems meet, and operational evidence. Not yet tested.

## Running epics in parallel

Not yet tested. Pilot runs were strictly serial, and the plant app's first release will be too. When I try a parallel wave, published reports suggest these as the minimum:

- Two or three lanes, not more.
- The architect marks each parallel epic's boundary before the run: the folders it owns, shared files frozen or given one owner, interfaces agreed.
- Each epic works in its own worktree and can start its own copy of the app.
- An integrator merges one epic at a time onto the latest `main` and runs the full test suite after each. A failing branch goes back to its own agents.

## What the pilot runs can't tell yet

- Whether locked acceptance tests, the doc writer, the end states and the failure report work. Nothing failed, and none of them existed.
- Whether any of this holds for a multi-file codebase with a running app. Both deliverables were single notebooks.
- Whether the deny rules work during a run. None fired.
- Whether a long run needs splitting. The orchestrator reached about 260 thousand tokens of context in pilot 1 and 237 thousand in pilot 2, both with six epics.
- Whether the results hold with another model. Every agent ran Claude Opus 5.5 at high effort.

The open ideas are in the [backlog](BACKLOG.md), with what each one waits for.

## Templates

The [templates/factory/](templates/factory/) folder holds the run kit from the pilot runs, generalized: the rules file, plan, run charter, pre-flight, environment file, epic file, run log, review checklist, merge guide, the agent role files and settings, the kickoff prompt, and the owner's steps before and after the run. They are written for Claude Code, and CC0 1.0 like the other templates.

## Closing thought

A good service isn't the one where nothing goes wrong. It's the one where the menu was clear, every station knew its job, every plate crossed the pass, and the kitchen wrote down what to change for tomorrow. Two services in, the kitchen runs. The next one is the first I'll cook for guests in the open.

More dishes in the kitchen. 👨🏾‍🍳
