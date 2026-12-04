# Worktrees and tasks in parallel

Read before two tasks of one slice run at the same time, and before a slice starts its worktree because the checked-out tree is live.

## The slice's worktree

The slice's worktree is a sibling folder of the repository named `<repo>-<NN>-<slug>` (`git worktree add ../<repo>-<NN>-<slug> -b flow/<NN>-<slug>`). `ship` removes it after the merge. Tracked flow files (STATE.md, REVIEW.md, VERIFY.md) name a worktree by its folder name or a path relative to the repository (`../<repo>-<NN>-<slug>`). Absolute paths appear only in commands and in reviewer briefs.

## Tasks in parallel

Independent tasks may run in parallel only on disjoint files, each in its own worktree created by hand from the slice branch on a branch named `task/NN-<n>`, made by hand because an agent's own worktree isolation may branch from elsewhere; merge each back into the slice branch, then run the full check. Never merge a change to a file that a running job executes from that checkout (a shell script is read as it runs, so the change alters the run); wait for the job to end, or start long jobs from a worktree of their own. A gate that snapshots or mutates the tree while it runs (a mutation runner) counts as such a job for every file in it: tasks that run beside it work in worktrees of their own, even on files disjoint from each other. A task whose Verify needs another task's work (marked `Verify after: merge of task N` in the plan) is coded in its worktree and verified after that merge; its commit carries `Verified: not yet -- runs after merge of task N` (`files.md` Commits), and the real `Verified:` line goes on the follow-up commit once the run has passed.
