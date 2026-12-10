<!--
From AI-Assisted Software Engineering templates v1.4.0 (CC0 1.0):
https://github.com/miguelmog10/ai-assisted-software-engineering/tree/v1.4.0/templates/factory
-->

# Launch: your steps up to the opening message for the architect

About 30 to 60 minutes, most of it the product brief. Nothing here starts any autonomous
work. The architect chat prepares the run with you, and the agents start only at the end
of `dev/PREFLIGHT.md`.

## 1. Write a short product brief

One or two pages. At minimum: the vision and the problem, the target users, the core
features with what "done" means for each, the non-goals, the scale level, and the
constraints (stack, where it runs, what must stay possible later). The non-goals matter
most: they keep the run from gold-plating.

## 2. Make the project folder

Put the brief in it, plus anything the work is judged against. Do not run `git init` yet:
that is a pre-flight step, after the `.gitignore` is in place.

Create `outputs/` in the folder and copy `MY_RUN_NOTES.md` into it. Write your minutes in
as you finish each step, starting now.

## 3. Make six decisions

| Decision | Suggested answer |
|---|---|
| Repo | `<owner>/<project>`, private |
| Tracked inputs | What you are allowed to share, yes. Third-party documents, no |
| Size budget | Let the architect propose one after reading the brief |
| What this run tests | One change from the last run. Fixes for problems the logs proved can come along |
| Model and effort | The same as the run you compare against |
| Stop rules | The defaults in `PLAN.md`, unless you have a reason |

## 4. Open the architect chat

Start a new chat with your most capable model, connect the project folder, and paste the
message below with the brackets filled in.

```text
Hi Claude. You are the architect for [what the project is]. I want to build it with an
autonomous, multi-agent Claude Code run, following my software factory:
https://github.com/miguelmog10/ai-assisted-software-engineering/tree/v1.4.0
Read FACTORY.md first, then PRINCIPLES.md and PLAYBOOK.md, then the run kit in
templates/factory/.

You don't do the work. You prepare the run with me, I start it in a terminal, the agents
do the work, and I bring the results back to you.

My product brief is in [path]. Please:
1. Read the factory, then my brief. Give me a short summary: what the deliverable is,
   what decides "done", whether a fully autonomous run fits, how many epics, and how long
   the run should take.
2. Stop there. We'll confirm the scope together. Ask me what you can't decide from the
   files.
3. After I say go: fill in every template from templates/factory/ and write them into my
   folder, with our decisions as decision records in dev/decisions/. Settings and role
   files go in dev/claude-config/. Then read the key files back from disk and confirm
   nothing still contains double braces.
4. Tell me to follow dev/PREFLIGHT.md, and stay available while I do.

My decisions: [the six from step 3].
This run tests: [the one change].
Ground rules: don't run git commands, install anything or start any autonomous work.
Write only inside [project folder]. Plain words and short paragraphs, please.
```

## After that

1. The architect answers with the summary. You discuss and say go.
2. It writes the filled-in files and reads them back.
3. You follow `dev/PREFLIGHT.md`, then paste `KICKOFF_PROMPT.md`.
4. From the closing report onward, follow `AFTER_THE_RUN.md`.
