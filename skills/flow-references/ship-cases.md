# ship: rules for particular cases

Read the section that matches before the ship step it applies to.

## Numbers

All-zero agent time, inputs and helper agents for a slice that was worked on means the scorecard found no session logs in any folder the slice's sessions started in (ship step 2 names them): check that each was run, then record `not measured` with the reason, never zeros.

## Stray files

Untracked files under `.flow/` that an editor or sync tool left behind (conflict copies, backups) and whose content git already holds are moved out of the tree, to a temporary folder outside the repository, neither deleted nor committed; one with content git lacks is committed or shown to the owner.

## Running version

Before the smoke check, the new version must be the one running. For an image pulled automatically (Watchtower and the like), wait for the build run to finish and compare the running image's revision label with the merge commit; a container restart time is not proof.

## Reopening

A failed smoke check is rolled back before anything else: deploy the previous version again by the project's own deploy route (its last tag, or the commit before the merge), or revert the slice on main (its merge with `git revert -m 1 <merge>`, or, when it was fast-forwarded, its commits with `git revert --no-edit <first>^..<last>`), with a `Verified:` line naming the smoke check, and deploy that; then run the smoke check on the restored version, and record both runs in the slice's FIX.md. A deploy that cannot be undone (a data migration, a store submission, a public release, mail sent to people) has no rollback: the owner hears at once, and the fix goes forward on the reopened slice. Then the slice reopens: the owner hears about it at once, the branch `flow/NN-<slug>` is switched to again with main merged into it, or created from main when it is gone (after a revert on main, its first commit reverts that revert or those reverts, with a `Verified:` line, so the slice's code comes back), the failure goes to the slice's FIX.md, the root STATE.md names the slice again, its ITEM.md says `active` with `shipped:` cleared, its line goes back to the top of ROADMAP.md and its STATE.md says `Step: fix`; after fix and verify of the touched criteria (or fix's own rerun, fix step 3), ship runs again.

## After the deploy

A slice that ships a scheduled or unattended job reads back, from the job's own log, the first run the scheduler starts after the deploy (it shows the job still starts) and the first scheduled run that goes through the changed code. Before reading the log, wait, with a deadline of at least the job's interval plus its start delay, until the scheduler's own record shows a run since the deploy (its run count or last-run time): a log read before then is empty and says nothing about the job. For a job that reaches that code only on an event (an item waiting, a file arriving), wait for it with a deadline stated in the report and sized from the job's own bounds (its interval, retry backoff and deferral limit), read from its code or log before the watch starts: the longest possible deferral plus at least two backoff periods, or, where the event cannot be made, record it as evidence owed with what will trigger it. Code that runs only when someone starts it by hand (a command, a menu action) has no scheduled run: start it once yourself where you can; where only the owner can, record `first real use owed, started by the owner` and read back that use when it comes. Those runs are post-deploy evidence.

A criterion left `open: after landing` (`owner-input.md`, Answers at verify) is observed as soon as the merge or deploy allows: its evidence, its verdict in VERIFY.md and the removal of its root `Carried:` line go on the records branch. One that waits for an event or the owner keeps that line, with what will trigger it. One that fails reopens the slice (Reopening).

## Ignored data

A slice can leave data that git ignores and no record lists (spike or run output, captured media, downloaded models). Before `ship` removes the slice's worktree, and when `pause` hands over, list each git-ignored file or folder of 1 GB or more that the slice created: everything ignored in its worktree, and in the main checkout the entries modified after `Started` (`git status --ignored --short`, then the size and modification time of each, by the platform's own means). Leave out regenerable build output (dependency, build and virtual-environment folders): `git worktree remove` deletes it with the worktree. Ask the owner once, every entry with its size (a question, not a gate; it can go with the sign-off message): delete, archive (where the owner names) or keep, and record the answer in a History line. Data kept or archived from a worktree is moved out of it before the worktree is removed, since `git worktree remove` deletes ignored files without asking. At `pause`, the list goes into the report and the question waits for `ship` unless the owner answers sooner.
