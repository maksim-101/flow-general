---
name: flow-small
description: Small-change lane of the flow method, outside the slice sequence. Takes one small change the owner asks for (a fix, a setting, a version bump, a wording change) from a checked proposal the owner approves to a merged and pushed commit, with no item folder and no slice records. Use when the owner asks for a small change, or asks for flow-small.
---

# small

Make a small change with one approval and no slice records, while still checking that the request was understood and that the change addresses the right problem.

Read `../flow-references/files.md` (relative to this skill's folder) once per session: its Branch and Commits sections hold for this lane. The lane runs in a flow project (one with `.flow/STATE.md`), and the session checks the lane's trailers itself before the push (`../flow-references/files.md`, Checking the trailers before a push).

## 1. Check that it fits

The change fits the lane when all of these hold:

- one task, which one sentence describes, with a done state the owner could check, touching a few files and taking well under a session;
- no decision for the owner beyond approving the proposal (step 2), and nothing the owner must judge by seeing or trying the result;
- no new dependency;
- no risk trigger from `files.md` Sizes, except a change to running production infrastructure that stays small: one service or stack, a rollback of one command (a revert and a redeploy counts), no data migrated or deleted, no change to credentials, authentication or what is reachable from the internet, and a live check after the deploy that asserts what the service returns;
- in a project with a tracker (`../flow-references/tracker.md`), never: the project's own rule for a change applies;
- when a slice is open and the change touches files that slice has changed, never: the change goes into that slice as a fix item or a task.

When one of these fails, say which one and offer where that bullet sends the change (the open slice, or the project's own rule), otherwise `flow-brief`, sized quick where `files.md` Sizes allows it. Stop there.

## 2. Look, then propose

Before any edit, find the problem in the project: read the code, the config or the document, and reproduce or observe it where one command, a log or a test can show it. Then send the owner a short proposal and wait for the answer:

- what you understood the request to be, in your own words;
- what you found: the cause or the place to change, with the evidence (a file and line, a log line or command output);
- the change: the files and what changes in each, and the existing tests whose assertions change;
- the check that will show it worked, the rollback, and for infrastructure the deploy and the live check;
- which documents the change makes untrue (README, changelog, design, architecture, deploy or operations notes, AGENTS.md and any document AGENTS.md says changes together with it, example settings, text shown in the app), each corrected in the same commit; the change's commit message carries `Docs: <document> updated; <document> unchanged: <reason>` or `Docs: no change needed: <reason>`;
- one line on why it fits the lane.

The proposal opens with the ask ("Go with this change?") and what follows from a yes. The owner's yes is the go for steps 3 and 4; a correction is worked into a new proposal. An instruction that answers a description you gave after this look, the description naming the change and its check, counts as the yes, and the approval commit quotes it; an instruction given before this look, or one answering a description from an earlier look or a record, is the request, so look and propose first. When the look shows the request rests on a wrong premise, or that the right change is bigger, say so in the proposal and offer `flow-brief`.

## 3. Change and check

Resuming an existing `small/<slug>` branch, read its last `wip: in progress` commit (`flow-pause`) first and go on from its Next. Right after the yes, create the branch `small/<slug>` from main in a command of its own, in a worktree (`git worktree add ../<repo>-small-<slug> -b small/<slug> main`) unless the checkout is on main with nothing uncommitted and its tree does not run live. Its first commit, in a command of its own, is an empty one (`git commit --allow-empty`) whose message gives the proposal in a few lines and the owner's approval with its date; it is the lane's record of that decision, and the branch tells a later session that the change is open.

Make the change the owner approved, nothing else. A change in behaviour gets a test that fails without the change (reintroduce the defect once to see it fail); a setting, a version or a text gets the check named in the proposal. Run the project's full check where it has one, in a form that names each failing test (pytest `-rf`, or the stack's equivalent), after the last edit: an updated test means another full run. An entry under `.flow/` that the change settles (an item it finishes, a `Carried:` line) is updated in the same commit. Commit with the `Verified:` trailer, and `Rollback:` when undoing takes more than a revert (`files.md` Commits), and a third trailer `Flow: small`.

Stop and go back to the owner when the change grows on the way: a file the proposal did not name, a decision the proposal did not cover (changing an assertion of a test the proposal did not name is one), a check that fails for a reason you cannot explain, or a risk trigger the look missed. Keep the branch, say what you found, and offer either a revised proposal or `flow-brief`, with what you learnt.

## 4. Merge and finish

When main moved since the branch started, merge main into the branch and run the full check again. Then fast-forward main from the checkout that has main checked out (`git -C <that checkout> merge --ff-only small/<slug>`; without a worktree, switch that checkout back to main first), push main in a command of its own (only after `git log --format=%B main..small/<slug>` shows every commit of the lane with its trailers), and remove the worktree, then delete the branch as ship step 3.4 does (`git merge-base --is-ancestor`, then `git branch -D`). For infrastructure, deploy as the project deploys and run the live check. A failed live check is rolled back at once, the same way: a revert commit on `small/<slug>-revert` with the trailers and `Flow: small`, fast-forwarded and pushed, then the redeploy, and the owner is told.

Report in a few sentences: what changed, the check and its result, the commit, and for infrastructure the live check, ending with the handover line for a slice boundary (`files.md`, A fresh session after every finished step). `git log --grep 'Flow: small'` lists these changes for an audit; an area that keeps drawing small changes is worth an item of its own.

**Done when** the owner approved the proposal, the change is on main with its trailers and pushed, the live check ran for an infrastructure change, the branch and worktree are deleted, and the owner has the report; or the change was handed back to the owner with a revised proposal or `flow-brief`, its branch kept.
