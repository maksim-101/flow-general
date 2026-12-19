# Briefing a helper agent that changes files

Read before the first spawn of an agent that edits or commits.

A helper agent that changes files gets its brief in this shape, filled in, nothing left as a placeholder:

```
Objective: <the task's Goal>, serving <the brief's outcome>
Dispatch: <task number>.<n>, n starting at 1 and raised when the task goes to a new agent; resuming a stopped agent keeps it
Files: <the task's Files>. Do not touch: <files and areas outside the task>
Read first: <files, the plan's route section>
Branch: <slice branch or worktree path>; check it before the first edit; every git command names the worktree's absolute path written out after git -C, the commit in a command of its own
Verify: <exact command>; run it before the first edit as your baseline, and after; a task that changes output other code reads (a report, a shared format, a ranking) also names the wider regression set; output saved as evidence has the home-directory path replaced by `~`
Commit: <message>; you add a Verified: trailer as one line, the command you ran and its result on the same line as `Verified:`, from a run made after your last edit (a reader of the log takes that line alone, so a heading followed by a list fails); a Rollback: trailer only when undoing takes more than a git revert, naming that step; another file you had to change is named in the message with the reason; do not push
Stop: when Verify fails twice, stop and report; no third attempt
Report (sent on failure too): the dispatch, then done / not done / what surprised you / where the brief conflicts with the code, and the commit hashes; a failing test of code another project or session owns may come from a change there mid-run: report that project's current commit, never call it flaky
```

On its return the main loop compares `git diff --name-only` of each commit with the task's Files. A file outside them that the commit message names with a reason is accepted (a small adjacent fix, build step 2.2); an unnamed one is a finding for review. Before a task goes to a new agent, the earlier one is stopped where the host allows. A report counts only for the current dispatch: a late one from a superseded dispatch is set aside, and any commit it made is checked before it stays. A helper agent stopped mid-task with no report (a usage limit, a crash) is resumed where the host allows; otherwise the main loop checks its worktree and commits or discards what it left, and names that in History.
