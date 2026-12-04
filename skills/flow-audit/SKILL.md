---
name: flow-audit
description: Audit step of the flow method. Finds what a whole project can drop (dead, inert at runtime, duplicated, or kept on an expired premise) from separate evidence sources, rechecks every claim a verdict rests on, and turns the cut candidates into ROADMAP rows. Use when the owner asks what can be cut, or when flow-next finds no planned items left.
---

# audit

Tell the owner what the project carries that it no longer needs, with each verdict backed by evidence a reader can check, and hand the cuts to the normal slice sequence.

Read `../flow-references/files.md` (relative to this skill's folder) once per session: the audit row of its sequence table applies here, its Who does the work and `host.md` beside it name who does the work, and its Evidence classes points to their definitions.

## 1. Set the scope

The audit is read-only on the project's code and data: no edits, builds, test runs or installs; it writes only its note, the items it proposes and its own line in the root STATE.md. Runtime data (logs, history databases, usage counters) is read from a copy. Scripts that read it run isolated from the project's own code (for Python, `python -I`), and wherever the data holds user content they report counts only, never quotes or samples.

Note the start time in UTC. When the project has `.flow/`, create a short branch `audit-<date>` from main (in a worktree when the tree is live, `files.md` Branch) and add the line `Audit: audit-<date>, started <UTC time>` to the root STATE.md there, so `flow-next` and `flow-pause` can see it; nothing in an audit ships, so it is no slice branch. Without `.flow/` (a GSD project, say), the audit writes its note where the project keeps notes (`.planning/notes/` for GSD) on a short branch the same way, and stops at the note: turning cuts into that method's tasks stays with that method. A root STATE.md `## In progress` section, written by `flow-pause`, is resumed first, as `../flow-references/resume.md`, In progress, says; the audit's first commit removes it.

Find the evidence sources the project has: its runtime logs and which code writes them, its history or usage stores, its test and script folders, its decision records (AGENTS.md, `.flow/`, `.planning/`, memory notes, seeds).

**Done when** the scope, the sources and the start time are written at the top of the audit note draft.

## 2. Gather facts, one source per agent

Spawn read-only agents in parallel, each with an explicit model (the model `host.md` names for this step) and one evidence source. Each returns facts with `file:line` or a count and recommends nothing; verdicts stay with the main loop.

1. **Reachability:** for each file or component, what references it and from which path (default, opt-in setting with its default, debug-only, test-only, unreachable), and whether it ships in the release build or deployed artifact. Scripts and build files included.
2. **Runtime use:** how often each feature or path actually runs, from the project's own logs and stores. Name the code that writes each log in the agent's brief, so it does not spend its time learning the schema.
3. **Trouble:** fix and revert counts per file and component from git, open todos, backlog rows, seeds and open items in notes, and whether the trouble is falling or still active.
4. **Premises:** for each component over about 300 lines, the decision or spike that justified it, and any later finding that undercut it while the code stayed.
5. **Per platform or component:** feature inventory, vestigial code, duplication with the other platform or component.
6. **Tests and tooling:** identical test copies, tests that assert nothing, tests that depend on local files, flaky or slow tests, stale scripts, logs nobody reads.

The wording is generic on purpose: for an ops, document or data project, read "what references it", "what uses it at run time", "what keeps breaking" and "why it exists". A project without a runtime log skips agent 2 and records "no runtime evidence" for every component.

**Done when** every agent has returned.

## 3. Adjudicate

- **Recheck every claim a verdict rests on** against the source before using it. Agreement between two agents counts as one finding, corroborated; never as two.
- **Recount every derived figure.** A ratio, percentage or rate whose parts come from different fields or sources is counted again at the source, with its units stated, before it enters the note.
- **"Dead" by text search needs its indirect consumers checked:** helpers that keep the symbol alive, dynamic dispatch, reflection, config or string references, scripts and build files. A file whose function a live path still calls is not dead, whatever else in it is.
- **Size never decides a verdict.** The largest file is often the one carrying the load.
- Give every verdict its evidence class from `../flow-references/verify-cases.md`, Evidence classes: only runtime counts make a component **proven unused**; without them it is **unproven, unreachable by code** or **unproven, reachable**. An unproven, reachable component is never cut on code reading alone.

For a long list of deciding claims, a fresh verifier can check them against the source; recheck every false verdict it returns.

**Done when** every candidate has a verdict, an evidence class and the claims it rests on rechecked.

## 4. Write the note and have it reviewed

`.flow/audit-<date>.md` (or the project's notes folder, step 1):

- a table per component: size, reached from, runtime evidence, trouble, governing decision, verdict, evidence class, provenance of each figure;
- the cut candidates in four classes: no-ops (settings or code paths that change nothing the user gets), dead code, inert at runtime, expired premise;
- the candidates grouped into proposed slices (step 5), each quick group with its done criteria written out;
- strategic questions: what the evidence raises but cannot decide;
- `Needs you`, `Changed`, `Found` at the end.

Before handing it over, have a model outside this session's context review the draft (an outside-model consultation, or a fresh agent with the strongest model `host.md` names given only the note and the repo path): which figure is not traceable, which verdict outruns its evidence, which candidate is missing. Fix the note or record why not.

**Done when** the reviewed note is committed.

## 5. Write the rows and hand over

With `.flow/`, write one item (`planned`, its ITEM.md and a line in ROADMAP.md) per group, each linking its lines in the note:

- **Dead code, identical copies, no-ops nobody sees** (no change to what any user gets): quick slices, provided no risk trigger from `files.md` Sizes applies; the note says that it was checked.
- **Inert at runtime, expired premise, anything a user would notice going away:** standard slices; the owner's call on each cut is a `[judge]` criterion in that slice's brief.
- **Unproven, reachable candidates:** either a small instrumentation row that counts use for a stated period, with "cut waits on row NN" in the cutting row's outcome line, or a `[judge]` item at the cutting slice's brief asking the owner whether it is used; the owner's answer is recorded as the evidence.
- **Strategic questions** get no row; they are listed for the owner's information and need no answer.

Commit the note and the items on the audit branch, remove the `Audit:` line, and merge the branch as `ship` step 3.1 merges. Then give the owner the note's `Needs you`: the proposed groups, each with its size and criteria. Nothing waits on an answer; the rows go through `flow-next` like any other.

When the owner answers, record the answer in the note first. A quick group the owner approves, with its done criteria already in the note, counts as that slice's brief approval: create `flow/NN-<slug>` from main, write its `SLICE.md` `Brief` section from the note with the approval and a pointer to the reply, write the slice's STATE.md with `Step: plan`, `Started:`, `Risk: none`, the approval under `## Decisions` and a History line, set the root STATE.md to `Slice: NN-<slug>`, and mark the item `active`. A group the owner rejects is marked `dropped`.

**Done when** the reviewed note and the rows are on main and pushed (without `.flow/`: the note is committed and merged), and the owner has the proposed groups.
