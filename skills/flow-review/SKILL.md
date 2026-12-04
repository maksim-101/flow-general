---
name: flow-review
description: Review step of the flow method. Has fresh-context reviewers check the slice's diff for correctness, minimality against the brief and, for heavy slices or risk triggers, security; records and disposes of every finding in at most two rounds. Use after build, before verify.
---

# review

Have someone other than the writer look at the change, settle every finding, and stop after two rounds.

Read `../flow-references/files.md` (relative to this skill's folder) once per session. Findings use its BLOCKER / WARNING / NIT scale.

## 1. Round 1: the full diff

The diff is the slice branch `flow/NN-<slug>` from `git merge-base main HEAD` when STATE.md says `Review from: merge-base` (a unit carried in before its review, with main merged in), else from `Base:` if set (a merged fork base), otherwise from the main commit it branched from (`git merge-base main HEAD`); use the same start for the minimality review's range. Read the project AGENTS.md `## Working rules` (if any) and check the diff against them; read STATE.md `Risk:` for the security focus and `Carried:` for items build passed on; each carried item gets a finding row. Run, each with fresh reviewers:

- **Correctness:** the correctness review on the slice branch: level `low` for quick slices, `medium` for standard, `high` for heavy.
- **Minimality** (standard and heavy): the minimality review, reporting only, over `<start>..HEAD`, `<start>` being the diff start above, with the brief's outcome as the goal. It reports only; fixes go through step 2 like every other finding. Its `ask:scope` findings are questions for the owner.
- **Security** (heavy, or whenever the diff hits a risk trigger): the security review, scoped to the diff and the named trigger, writing no artifacts.

Every reviewer's prompt carries the slice's data rules (paths or data the brief, the working rules or the owner put off limits) and the instruction to put them into any prompt it or a skill it runs hands on, since a nested reviewer sees only its own prompt. When the slice works in a worktree other than the session's cwd, every reviewer is given the worktree's path and the diff range; a reviewer that cannot be pointed at a path is replaced by one that can, named in REVIEW.md.

A quick slice stops after this round: dispose of its findings as below, rerun the full check and the Verify of each task the fixes touched (step 3's first sentence), commit, and go to verify.

Each reviewer answers for every part it was asked to cover, with findings or an explicit `no findings`. A reviewer that returns nothing, or leaves a part without either answer, is run once more; if it fails again, REVIEW.md records that part as `not reviewed`, and it goes to STATE.md `Carried:` as a gap for verify. A `no findings` returned after almost no tool calls (the diff was never read) counts as an empty answer. REVIEW.md records beside each answer what the reviewer covered (the files and tests it read, the commands it ran), so a `no findings` shows its reach. A part a host hook withholds from the reviewers (a file whose content it redacts) is recorded as `not reviewed` with that cause and goes to `Carried:` the same way. A missing answer never counts as a clean one.

**Done when** every reviewer has returned or its part is recorded as `not reviewed`.

## 2. Dispose of every finding

Write `.flow/NN-<slug>/REVIEW.md` (quick: the `Review` section of `SLICE.md`): one row per finding with an id (R1, R2, … numbered on across rounds), severity, a one-line summary and a disposition:

- **fix:** applied now;
- **won't fix:** with the reason;
- **defer:** becomes a ROADMAP row or an open item in the brief;
- **owner:** changes a done criterion or the scope, so it is a question for the owner, not a fix: asked once the check below leaves it open, all such rows in one message, with `Waiting on: the owner: R<n>, …`; round 2 runs meanwhile, and a fix the answer brings after it goes to `fix`.

Check a reviewer's load-bearing claim against the code before acting on it. Before a finding goes to the owner (an `ask:scope`, a collateral-edit flag), check whether PLAN.md, the brief or the task commits already answer it; only what they leave open is a question. Check every proposed fix against the done criteria it touches and against the behaviour the brief keeps unchanged (a path it says stays as it is): a fix that would break one (strip the evidence a criterion relies on, undo a chosen behaviour) is `won't fix` or an owner question, never applied. A finding that shows existing evidence was obtained by a workaround or is otherwise no longer valid goes to STATE.md `Carried:` as `verify: redo criterion N`. A fix that adds, removes or narrows a guard, cap or condition is checked against every caller path it sits on before it is applied, including paths that reach it before state exists that only another path creates (a handler registered when an object is first built, a cache filled on first use). A finding that removes or bypasses something (an unused function, a dead branch, a library said to be unneeded) is checked against the callers of what it removes, including calls through saved references and wrappers, not only against the definition. Apply the fixes, inline or through a mechanical-edit agent with an explicit model, briefed in the shape `../flow-references/delegation.md` gives, and commit them with the usual trailers before round 2, noting the last commit before the fixes as round 2's start; a session can stop at any tool call, and uncommitted fixes would be lost with it.

## 3. Round 2: only the fixes

First rerun the slice's own checks: the full check command, in a form that names each failing test (pytest `-rf`, or the stack's equivalent), and the Verify of every task whose files the fixes touched. A failure there that is not inherited (build step 1) is a new finding before any reviewer runs. Then review the fix commits (`<round 2's start>..HEAD`) at the same level: the correctness review where it can be pointed at that range, otherwise a fresh agent given the range and the slice's path as in round 1 (`../flow-references/host.md`, the reviewers of a slice in a worktree, and of review round 2), and hand it the ids of the round-1 rows marked fix: for each it answers resolved yes or no, and REVIEW.md records the answer on the row. A row answered no is still open. Findings in code the fixes did not touch are recorded as `defer`, not chased, except a BLOCKER or WARNING against one of this slice's done criteria, which goes to `fix` as the next paragraph says. New findings inside the lines the fixes changed get ids and dispositions as in step 2; an open BLOCKER or WARNING among them goes to `fix` as below.

After round 2, an open BLOCKER or WARNING goes to `fix` by default, which proves it with a regression test instead of another review round. The owner is asked only to accept one unfixed; their reason goes into REVIEW.md. There is no round 3.

**Done when** every BLOCKER and WARNING in REVIEW.md is fixed, sent to `fix`, recorded `defer` or `won't fix` with its reason where steps 2 and 3 call for it, accepted by the owner, or answered by the owner and the answer carried out (a fix, a deferral, an amendment through `owner-input.md`), the full check is green (inherited failures aside, build step 1), the commits are pushed (each push in a command of its own), and STATE.md says `Step: verify`, or `Step: fix` when a BLOCKER or WARNING went to `fix`, with a History line.
