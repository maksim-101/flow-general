---
name: flow-next
description: Entry point of the flow method. Reads .flow/STATE.md, says where the work stands and names or runs the next flow step. Use at the start of a session, when resuming work, or when asked what's next or where a project stands.
---

# next

Answer "where are we and what comes next" from the files.

Read `../flow-references/files.md` for its sequence table. Paths starting `../flow-references/` are relative to this skill's folder.

## 1. Read the state

In a project with a tracker, `../flow-references/tracker.md` says how to find the open slice and the next work, and what the report adds.

- `.flow/STATE.md` exists: read it.
  - A root file with an `Audit:` line means an audit is running on that branch. Report it, and resume it with `flow-audit` when the owner asks.
  - Read the open slice's STATE.md (the root file's `Slice:` names its folder), that slice's files and `git log` since `Started`. When the slice works in a worktree, main's root file does not name it: check `git worktree list` and the `flow/*` branches, and read the STATE.md on the slice branch.
  - A local `small/*` branch is an open `flow-small` change. Name it in the report with its first commit (the approved proposal), and resume it with `flow-small` when the owner asks.
  - A branch `adopt-flow` or `adopt-flow-2` not yet in main: its inventory waits for the owner's approval (`../flow-references/adopt.md`, What `flow-next` says about adoption).
  - With `Slice: none` everywhere, list the open items (`git grep --untracked -E "^status: (planned|active|waiting)" -- ":(glob).flow/*/ITEM.md"`) beside ROADMAP.md, and give the number of ideas without their content. The next step is `brief` for the first `planned` item in ROADMAP.md, named with its `why:` line.
  - Check the files against git, and report any mismatch instead of trusting the file. Each step History records as done has its commits. Every worktree path STATE.md names outside `## History` exists in `git worktree list`, and a `flow/` worktree whose item is shipped or dropped is offered for removal (the commands: `../flow-references/items.md`, Dropping an item). Each `Carried:` line (the slice's, the root file's, and the item's `## Carried in`) is still open; name one that History or a later commit shows done or contradicted, and offer its removal.
  - Read the slice branch's AGENTS.md diff against main (`git diff main...<branch> -- AGENTS.md`). Standing decisions written on the branch hold for the slice.
  - When the slice resumes after the owner rejected its result, or more than a day after the slice branch's last commit, follow `../flow-references/resume.md`, A slice that lay still, before the step resumes.
- No `.flow/STATE.md`: follow `../flow-references/adopt.md`, What `flow-next` says about adoption.
- Both `.flow/` and `.planning/`: a migrated GSD project. Untracked GSD leftovers in `git status` (an empty phase folder, a GSD state or handoff file) are named once as a cleanup to offer, not as work.
- Name as due each `status: waiting` item whose `waiting_until` or `recheck:` date has passed, or whose event shows in the files. Ask about one whose event lies outside the repository on its recheck date.
- `.flow/` with `Slice: none` and no `planned` or due `waiting` item: mention `flow-audit` in one line of the report, beside a new brief, as a way to find what the project can drop. It is not a question.

If another session may hold this checkout (uncommitted changes this session did not make, a branch switched since the last report, or the owner says so), say so first and propose a worktree before any edit.

If the root STATE.md has an `## Incoming` section, settle each line first as `../flow-references/other-sessions.md`, Handovers into this project, describes.

If STATE.md has an `## In progress` section, the slice was paused mid-step: resume it as `resume.md`, In progress, says.

## 2. Report

In three lines: the slice and its step, the next concrete action, and what it waits on. If it waits on the owner, state the decision and its options.

At `Step: verify` waiting on the owner, the owner's answer is the input: findings go to `flow-fix`, and `flow-verify` step 4 records a sign-off.

## 3. Continue

If STATE.md waits on the owner, state the decision and stop. If it waits on `host:`, check that state. Still unmet: say what would meet it and stop; once its window has passed, follow `../flow-references/verify-cases.md`, Test environments and substitutes, for owed evidence. Met: set `Waiting on: nothing`, commit, and continue. Otherwise the owner asking for `flow-next` is the go. Invoke the next step's skill by its full name (`flow-<step>`) at once; `flow-audit` only when the owner chose it, and `flow-pause` to stop for now.

**Done when** the owner knows where the work stands and the next step is running, or the decision it waits on has been put to the owner.
