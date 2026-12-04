---
name: flow-pause
description: Pause step of the flow method. Stops work mid-step in an orderly way so a fresh session can resume exactly where this one stopped - work committed and pushed on the slice branch, what was in flight written to STATE.md, background processes stopped or recorded. Use when the owner wants to pause, stop for now, continue later, or hand over to a new session, or when the context is too long to finish the step.
---

# pause

Leave the slice so that `flow-next` in a fresh session can resume without this session's context. Everything this session knows that is not on disk is lost when it ends.

Read `../flow-references/files.md` (relative to this skill's folder) once per session.

At a step boundary with nothing in flight (a step just finished, or no slice open), pause only runs step 1's checks and step 3's report, and writes no `## In progress` section. A `flow-small` change in progress (a `small/<slug>` branch) has no STATE.md: step 2's lines go into an empty commit on that branch titled `wip: in progress` (`git commit --allow-empty`, with `Verified: not yet -- paused mid-task`), made after step 1's commit and pushed with it; there, that commit takes the place of step 2's STATE.md edits and commit. During an audit (the root STATE.md has an `Audit:` line) no slice STATE.md exists: step 2's `## In progress` section goes into the root STATE.md on the audit branch.

## 1. Secure the work

- Uncommitted changes on the slice branch: commit them. Work that passes its Verify gets the usual trailers; half-done work gets a commit titled `wip: <task>` with `Verified: not yet -- paused mid-task`. Never commit to main, and never leave a WIP commit where something runs live (see the live-tree rule in `files.md` Branch).
- Push the branch, in a command of its own (`files.md` Commits).
- Background work this session started (dev servers, watchers, long test runs, isolated test environments): stop what can be restarted cheaply; for anything left running, note what it is, how to check it and how to stop it. A slot this session holds in the host's resource gate is released, unless a run left running still needs it; then `Running:` names the slot.

**Done when** `git status` is clean on the slice branch, the branch is pushed, and every background process is stopped or recorded.

## 2. Write what was in flight

Add an `## In progress` section to STATE.md, short and concrete:

- **Doing:** the task or finding being worked on, and where in it (e.g. "task 4 of 6, the settings page saves, the open-tab update does not").
- **Tried:** each attempt so far and its result, so the next session does not repeat one.
- **Hypothesis:** the current hypothesis and the evidence for it.
- **Next:** the first concrete action on resume.
- **Running:** background processes left running, from step 1.

In `Tried:`, `Next:` and `Running:`, mark each claim about the environment (a credential present, a setting that survives a restart, a service's or machine's state) and each claim about a command or run (how long it takes, that it works or finishes) `observed <when, which run>` or `assumed`. A command that has never completed is written `never finished; <cause, or cause unknown>`, never given a duration. Setup steps the next session would repeat by hand belong in the project's committed setup script (see `../flow-references/verify-cases.md`, Long runs); `Next:` names the script instead of listing the steps.

Set `Next:` to the same first action, `Waiting on:` to the owner when a decision of theirs is pending, keep a `host:` wait that still holds, otherwise `nothing`, and add a History line `paused: <one line>`. Items owed to later steps go to `Carried:` as usual. Commit STATE.md, then push in a separate command.

**Done when** STATE.md holds the `## In progress` section and is committed and pushed (on a `small/*` branch: the `wip: in progress` commit is pushed).

## 3. Hand over

In a project with a tracker, keep or release the claim as `../flow-references/tracker.md`, Stopping, says.

Tell the owner in three lines: where the work stopped, what the next session will do first, and anything left running, and any ignored data of 1 GB or more (`../flow-references/ship-cases.md`, Ignored data). Close with: "Resume with `flow-next` in a fresh session; everything it needs is in `.flow/` and pushed."
