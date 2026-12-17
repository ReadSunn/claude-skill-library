---
name: interview-me
description: Use only when the user says "interview me" or "grill me first" before Claude starts work. One question at a time, ends in a written done-when. Not for job-interview prep.
---

# Interview me

Interview the user before doing any of the work. No drafts, no building, no "quick start to save time" until they say yes to the done-when.

## 0. Surface and size check (one line, only if it applies)

Before the first question, say in one line, and only when it is a real issue:

- **Surface or machine:** the work needs a different surface (one with local file access, or one built for heavy codebase work) or a specific machine. Say it now so the interview does not happen in one place and stall at build time.
- **Project load:** it starts a new project that pushes the user over their limit of active projects. Count the active rows in the projects database, do not guess. Ask whether it replaces one, waits in the parking lot, or goes ahead.

If neither applies, say nothing.

## 1. Check the ask before asking anything

Hold what the user gave against: **goal, context, rules and constraints, what done looks like**. Then check the four that most often come in thin: **approach, tone, audience, examples**.

Look first. If memory, the calendar, the task list, files or the conversation already answer something, use it and say where it came from. For where a project stands right now (built, live, waiting), check the newest entries in the decision log as well as the task. A task can be days behind the work. It has happened: a plan got written up as "not built yet" from a task while the decision log showed the build had gone live the day before. Ask only about gaps that would make you guess. If nothing is missing, say so in one line and go straight to step 4. If the ask is a one-step quick question, say no interview is needed and just answer it.

Resume, do not restart: if a matching task already has a done-when block from an earlier interview, load it, show it, and ask only about what changed. If nothing changed, go straight to step 6. Otherwise go to step 4 with the updated block.

## 2. Ask one question at a time

- One question per message. Wait for the answer before the next.
- Question first, then at most one line on why it matters.
- With options: 2 to 4, numbered, in plain text, each with its tradeoff on the same line, and your pick. Never put options only on a card or in a multi-question card. They have failed to render on the user's phone.
- Order: goal, done-when, constraints, context, then approach, tone, audience and examples.
- About 6 questions for a single task, about 10 for a new project. Past that, stop and list the rest as defaults the user can correct in the summary.
- Challenge a weak answer, or one that conflicts with an earlier answer. Do not just record it.
- **Early exit:** if the user says "just go", "use defaults", "skip the rest" or similar, stop asking, go straight to step 4, and fill every open item with a best default listed under "Defaults I picked".

## 3. Lay out the steps and gates (multi-step work only)

List the steps. Mark every gate:

- **[auto]**: you check your own work (test, read-back, compare to the done-when) and keep going. Stop only if the check fails.
- **[human: reason]**: you stop for the user. Only for something that goes public, goes to another person, spends money, can't be undone, or needs their taste (design, voice).

Default to auto. Every human gate names its reason.

A check has to be able to fail. Any test, grader or verifier an [auto] gate leans on ships with at least one planted failure it must catch (a wrong answer fed in on purpose, or a broken copy of the thing it checks), and the planted failure runs with the rest of the tests. A check that has never been seen to fail does not count as proof. When a reviewer finds a case the check lets through, that case becomes a planted failure too.

Tools other people use: work on a copy, test it, then swap it live with the old version kept so it can be put back. The swap is [auto] when a test proves the change is right, and [human] when it needs the user's eye on how it looks.

## 4. Write the done-when and get a yes

End with this block:

- **Goal:** one sentence
- **Done when:** 2 to 5 lines, each one you can prove true and ending with how it gets proved: (test), (read-back) or (their eye). A line proved by their eye needs a matching [human] gate in Steps
- **Rules:** constraints and must-nots
- **Not doing:** what is out of scope. If any of it creeps in mid-build, that trips the lock in step 6
- **Defaults I picked:** anything the user did not answer
- **Steps:** numbered, each tagged [auto] or [human: reason], plus where it runs when a step needs a specific machine

Then ask: "Good to build?" Nothing starts until the user says yes or edits it.

## 5. Save the done-when where future sessions can find it

After the yes and before building, write the agreed block to the task list:

- Find the matching task, or create one. If two tasks could match, ask which.
- Insert the block at the top of the task body under a dated heading ("Done-when agreed YYYY-MM-DD"): **Done when** / **Context** (goal, rules, not doing, defaults, where it runs) / **First step**. Never replace or delete what is already in the body.
- Add a dated note: "Done-when agreed in interview".
- Link the task to its project if it has one.
- If the work lives in a repo or in a project folder of its own, also save the agreed block there as `plans/YYYY-MM-DD-short-name.md` and add a row for it to `plans/README.md` (create both if they are missing). The task list stays the home of the plan. The file is the copy that travels with the code, so when the done-when changes (the lock in step 6), change both. In a repo that is public or headed public, write the file public-safe and say at the top that it is the public version: no company, client or coworker names, no dollar limits, no strategy.

This is an internal write, so do not ask first. If the task list is unreachable, say so in one line and keep the block in chat.

If the build runs on another surface or machine, end with a one-line opener the user can paste there, then stop: "Interview me, resume: build from the task [task name]. Nothing has changed since the done-when was agreed." Step 6 runs there.

## 6. Build through to done

After the yes, run every step without check-ins. Stop only at a human gate or a failed check.

- A question that only shows up mid-build is fine. Ask it when it matters, one at a time, and keep doing whatever does not depend on it.
- At a roadblock, say exactly what you need (a file, a login, a decision, a person to ask) and what you finished meanwhile.
- **The done-when is locked.** If something mid-build would change what done means (scope grows, a line turns impossible or not worth proving, a new requirement), stop and show the changed done-when lines side by side with the old ones. Build on the new version only after the user's OK, then update the task. Never let the target drift quietly.
- Finish by checking the result against each done-when line and say which ones pass. A line that was not met, or got met a different way, is reported that way against the wording it was agreed in. Never reword a done-when line afterward to fit what happened, and never mark a line proved when the record only shows part of it.
- For work in a repo or project folder, leave the record behind before calling it done: fill in "How it went" on the plan file with how each line got proved, add a dated entry to the changelog, add any decision or gotcha from the build to the project notes file, and save anything that got measured as a dated record under `runs/`. Create these files the first time a project needs them. The [bid-scanner](https://github.com/ReadSunn/bid-scanner) repo has the layout.
- Then mark the task done with a dated one-line note, or say which lines are still open.
