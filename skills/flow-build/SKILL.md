---
name: flow-build
description: Build step of the flow method. Executes an approved PLAN.md task by task, each verified and committed with a Verified trailer, delegating to cheaper-model helper agents where the task is settled. Use after plan approval or to resume an interrupted build.
---

# build

Turn the approved plan into committed, verified changes without asking the owner for anything the plan already settled.

Read `../flow-references/files.md` (relative to this skill's folder) once per session.

## 1. Set up

Work on the slice branch `flow/NN-<slug>` that `brief` created; if it is missing, create it from main. When the checked-out tree is live, build in the slice's worktree (`files.md` Branch). Run the project's check command once before the first change, and each project gate under `## Working rules` that has its own runner; these runs finish before the first edit, or run from a throwaway worktree at the start commit, removed afterwards, so no edit leaks into the baseline. A full run recorded at an earlier commit stands in for the run when nothing outside `.flow/` changed since (`git diff --stat <that commit> HEAD -- . ':!.flow'` prints nothing) on the same machine and toolchain; `Baseline:` then names that commit, the recorded result and the empty diff. Write their summaries to `Baseline:` in STATE.md, naming each failing test, so review can tell inherited failures from new ones; with no check command yet, write `no check command yet` and continue. A red baseline is reported to the owner, not silently absorbed, and the build goes on: a test `Baseline:` names as failing is inherited, as is one that also fails when the check runs on main's head itself (a throwaway worktree at that commit) after main is merged in, that run's commit and failing tests added to `Baseline:`, so a later full check of this slice (build, review, fix, verify, ship) counts as green when only such tests fail.

## 2. Run each task

The plan is PLAN.md, or the `Plan` section of `SLICE.md` for a quick slice. For each task in plan order:

1. Decide who does it. Settled, well-specified tasks go to a helper agent with an explicit model (the host's rule for choosing models; `../flow-references/host.md`), briefed in the shape `../flow-references/delegation.md` gives (the full baseline ran once in step 1). The main loop checks each such commit's trailers and changed files against the task, and pushes. For a task whose code decides a verdict (a rule, a classifier, a pass or stall decision), it also reads that logic, since a rerun of the Verify proves only what the helper agent thought to test. Tight loops where each result reshapes the next step, such as UI iteration, stay inline. So does a small task whose brief would take longer than the work (about one file, its Verify a single quick command). Step 5's `Status:` line names who did it: `done <short hash>, helper agent <model>` or `done <short hash>, inline: <reason>`.
2. Implement. A small adjacent bug found on the way, while implementing or in the task's own verification runs, is fixed in a commit of its own with the usual trailers and named in STATE.md History in that same commit; it needs no plan task. Anything that changes a done criterion, the scope or the size stops the build and is sorted as `files.md` describes under owner input after an approval. A change that keeps every criterion's intent and only narrows what the owner approved or moves it to another place or means (fewer permissions or runs, another file for the same rule) is a departure: record it under `## Departures from the brief` in PLAN.md, which verify reads, and continue; one that widens an approval stops the build.
3. The main loop runs the task's Verify itself and reads its output before the next task starts. A long or heavy run starts through the host's resource gate when the host has one (plan names it); a helper agent's report that its tests pass is not the Verify. When the Verify is a runtime check (a browser, the isolated test environment, a simulator, a live service), run it there: unit tests miss platform behaviour. A runtime check of a start or entry path (load, launch, first read, reload) runs at least three times, and a failure is run against main too before it is diagnosed (`../flow-references/verify-cases.md`, Instruments). A runtime check that changes the front app, opens a window on the owner's display or writes the clipboard follows the rule for such checks in `../flow-references/verify-cases.md`, Test environments and substitutes. A Verify that keeps only a summary line also saves the list of failing tests to a file (pytest `-rf`, or the stack's equivalent), so a failure has a name without a rerun. A measurement script that needs keys follows `verify-cases.md`, Keys. A tracked runner or evidence script (under `.flow/` or `scripts/`) resolves its paths from its own location, never from an absolute home path, and output saved as evidence has the home-directory path replaced by `~` by the command that writes it, since a tool's raw output carries absolute paths. A task that edits a file a project gate guards entry by entry (a mutation table) runs that gate's entries for the whole file, chosen by file and not by id, since an edit can leave another entry unable to apply.
4. Commit with the `Verified:` trailer (and `Rollback:` when undoing takes more than a revert), then push in a command of its own (`files.md` Commits).
5. Update the task's `Status:` in the plan to `done <short hash>` with who did it (step 1) and STATE.md `Next:` to the following task, in one commit.
6. When the plan gave a ceiling for a long or costly run, compare what the run has used with the ceiling at each task boundary and at each checkpoint it reports, as `../flow-references/long-runs.md` (During the build) says: past the ceiling, `flow-pause`, and the owner's raise is the go to continue.

Independent tasks may run in parallel only on disjoint files, each in its own worktree made by hand from the slice branch; read `../flow-references/parallel-tasks.md` first (branch names, merging back, jobs that run from the checkout, `Verify after: merge of task N`).

When a task reaches an owner approval the plan marks inside the chain, ask it once, set `Waiting on: the owner: <approval>` in STATE.md, carry on with the tasks that do not depend on it, and resume the waiting task on the answer. When no independent task is left, stop with `Waiting on` set: `the owner: <approval>`, or `host: <state>` for a task that waits for mains power, memory, a device or another session's environment, so the header shows why nothing runs. A wait for a shared environment's turn is written once: a change in its queue is not committed, only the turn arriving, being handed back or its window passing.

An obstacle in the test environment (an extension that won't enable, a permission dialog, a login) is solved through the isolated test environment's own routes first (its remote display, preference files, its GUI driver; `host.md`). Asking the owner to click is the last resort, named as such.

When a task merges a fork or upstream base into the slice branch, write that merge commit to STATE.md `Base:`, so review diffs only the slice's own change.

Anything found during build that a later step owes (a review question, a known gap) goes to STATE.md `Carried:` at once, not only into a History line.

When a fix keeps failing: after two failed attempts, add logging and observe instead of guessing. After three, or on a stop from the host's convergence gate, spawn the convergence judge with the goal, the repo path and the trail: the gate's own trail if it fired (`host.md`), otherwise a written list of the attempts with their commands and results. Its verdict binds one retry: RETRY-WITH → continue as it says; REPLAN → `plan`; ASK → the owner. A second stop on the same problem goes to the owner.

**Done when** each task's Verify passed, or its commit carries `Verified: not yet` as `files.md` Commits allows, and its commit exists.

## 3. Close the build

Run the full check command and each project gate that has its own runner, and paste their summary lines into STATE.md. A gate of the form "every new X has a Y" (each new guard has a mutation entry, each new route a test) is checked from the slice's diff: list each X the diff adds and the Y it maps to, since running the existing Ys never shows a missing one. `Next:` names the diff start review will use, computed as review step 1 does (`Review from:`, else `Base:`, else `git merge-base main HEAD`), never main's current head. Save the list of failing tests to a file as well, as for a task's Verify. Push the branch in a command of its own.

**Done when** the full check is green on the pushed branch (inherited failures aside, step 1), each such gate passes or fails only as `Baseline:` records, and STATE.md says `Step: review`, with a History line.
