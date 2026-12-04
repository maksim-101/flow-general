---
name: flow-plan
description: Planning step of the flow method. Turns an approved BRIEF.md into PLAN.md: the route chosen among real alternatives, then a short list of tasks each with the files it touches, what it affects and an exact verify command, and gets the owner's approval. Use after brief, or when build hits a change that invalidates the plan.
---

# plan

Decide how the slice gets built and what each change affects, so the owner approves once and `build` can run without asking.

Read `../flow-references/files.md` (relative to this skill's folder) once per session. Paths starting `../flow-references/` below are relative to that directory too.

## 1. Understand the ground

Read the brief and the code it touches. For a quick slice heading for a joint approval (brief step 4), the brief is still the draft. When that code is not in the repo yet (a fork or a dependency the slice brings in), read it from a scratch clone and record the upstream commit you read in PLAN.md. Delegate a sweep across many files to a search agent with an explicit cheap model.

Research only the unknowns the brief names, through the host's research route, with the output file at `.flow/NN-<slug>/research/<topic>.md`. Its sources are checked as `../flow-references/host.md` says.

Before building anything of your own, survey what exists, each with its numbers: in the repo, in earlier spikes and research, and outside it (the platform's own mechanism, libraries, services, datasets, templates). What the platform ships is the default unless it falls short for a stated reason.

When the plan rests on how a third-party API or service behaves, probe it live now, not from its docs at build. A criterion whose target has several granularities, a criterion that measures a property of something the platform displays, and an existing instrument a Verify relies on, are probed before approval as `../flow-references/verify-cases.md`, Probes before approval, says. A question that only a running system can answer becomes a spike task at the front of the plan.

**Done when** every clause of every done criterion maps to code you have read or to a task that will create it, and the code behind each command a Verify will run (the test tool, its helpers and fixtures) has been read too. A clause that calls something unused, or used only by what the slice removes (a setting, a symbol, a path), rests on a usage search over the whole repository for each such name, with the pattern recorded in PLAN.md.

## 2. Choose the route

For each choice that shapes the outcome (an approach, a base to build on, a data source, a way of measuring), compare at least two genuinely different routes, each with its evidence, its cost and what it bets on. Pick one, and record the strongest rejected route with the reason it lost. A run pre-registered before the slice: `../flow-references/long-runs.md`, Pre-registered runs.

Then think ahead: what the chosen route commits the project to and rules out, which other open work it touches (ROADMAP rows, other projects, standing decisions), and the earliest cheap signal that would show it is wrong. That signal gets a task ordered before any long or costly step (a training run, a migration, a large batch, a paid sweep). Every candidate such a step compares against gets a baseline first. A route that reuses earlier results proves them comparable first (`verify-cases.md`, Older evidence and reruns).

Size it to the slice: one line in `SLICE.md` for quick, a `## Route` section at the top of PLAN.md for standard, the full form for heavy.

**Done when** each shaping choice has its routes, its pick and its early signal written down.

## 3. Write the tasks

`.flow/NN-<slug>/PLAN.md` (quick slice: the `Plan` section of `SLICE.md`), one block per task:

- **Goal:** what is true after the task.
- **Files:** created or changed, including each document whose statements the task makes untrue. A task that builds UI names the chosen mockup it follows.
- **Affects:** callers, data, config, deploys, other projects. Name the second copy of any query, cap or branch you change. Before saying which tests the task breaks, search the tests for assertions on the exact calls or side effects it adds or removes, and for tests that scan a path the task adds files under (a test walking a directory for a forbidden call).
- **Verify:** an exact command that exits non-zero on failure, and what it prints on success. Its flags and arguments are copied from the tool's usage line (`--help`), never from memory. For a criterion about order (A before B, nothing after the last), it names the test assertion that checks the order, not only that both happen. A task that touches platform behaviour (a browser API, audio, storage, permissions, a third-party API's real response) names a runtime check on the target platform, not only unit tests. A task that adds a file under a path a project test scans has the full check in its Verify, not only its own tests. A function fed by a bounded read: `verify-cases.md`, Instruments.
- **Status:** `todo` when written; build sets `done <short hash>` and who did it after the task's commit.
- **Depends on:** earlier tasks, or none. When the task can be coded alongside another but verified only after that one is merged (its Verify runs on the other's runner or data), add `Verify after: merge of task N`.

Rules for the list:
- Each project gate under AGENTS.md `## Working rules` that applies to the slice is covered by a task or a task's Verify. A gate of the form "every new X has a Y" is verified from the diff, each new X mapped to its Y (build step 3), not by running the existing Ys.
- Below the tasks, a `Documents:` line names every document the project keeps, a docs folder as one entry (README, changelog, design, deploy notes, AGENTS.md, example settings, in-app text), each with the task that updates it or `unchanged: <reason>`. Ship step 2 reads the same list. The architecture document: `../flow-references/architecture.md`.
- When the slice crosses layers that are not yet connected, task 1 is a tracer: the thinnest path through all of them, verified end to end.
- If the project has no single check command, an early task creates one (`scripts/check` or the stack's equivalent) and later tasks extend it.
- A task fits about half a session. A slice of any size has at most six tasks. More means the brief was too big: go back to `brief` and split the slice. The exception is a brief that named a criterion to split off first: plan moves it into a `planned` item itself, trims the brief's criteria, and names this in its approval question. Never merge unrelated work into one task to stay under the cap. End-of-build gates (the full check, a project gate's full run) and post-deploy read-backs are not tasks: they belong to build step 3 and ship steps 3 and 4.
- Tasks that will wait on an account, a key or the owner go last. An owner approval the brief places in the middle of the chain (a list to approve before the step that uses it) stays there: the task marks it, and the independent tasks are ordered around it. Tasks that need a host state (on battery, on AC, a device attached) and share no data are marked order-free, so build runs whichever the host allows first without stopping the build or changing the plan.
- A criterion with several clauses maps each clause to a task, on every component the clause names. A list inside a criterion (the gates it names, the apps it covers) counts each item as a clause.
- A measurement a criterion rests on (latency, accuracy, size) runs on at least two representative inputs, not only the one the brief names.
- Each numeric pass condition is shown reachable before any costly run (`../flow-references/long-runs.md`, In the plan). A completeness bound on a long run is sized with the long-run rule on host sleep and downtime (`../flow-references/verify-cases.md`, Long runs), and the plan states the run's length to match.
- A step that installs or changes something on the host (a scheduled job, a service, a helper program, a login item) is marked owner-run or names the permission rule it needs. A slice's permission rules go into user-level settings or an approval given in the session, never into a settings file in a checkout that must stay on main.
- A costly live check (in the isolated test environment, on a device, against a paid service, or longer than about ten minutes) whose code path review or verify may still change is placed at verify, after review, or budgeted twice: a short tracer in build that shows the path runs, and the final run after the last change to that path. The plan says which, and its budget covers both runs.
- A long or resource-heavy run (GPU, much memory, hours of compute, a paid sweep), and a step the owner pre-approves on a condition, follow `long-runs.md`.

**Done when** every clause of every done criterion from the brief is covered by at least one task's Verify, or marked as a `[judge]` item for `verify`.

## 4. Check it (heavy only)

Spawn a fresh agent (the strongest model `host.md` names) with the brief and the plan, nothing else, and ask: which criterion is not covered, which assumption is untested, which fact on record or which route is missing, which task is larger than it looks. Fix the plan or record why not.

## 5. Get the approval

Open with the approval asked and what follows from a yes. Then present the plan as a short summary:

- what will change, what it affects, the order and the size;
- the chosen route and the strongest one rejected;
- every long or costly run with its expected duration, cost and ceiling (the approval is its go up to the ceiling);
- each place where it departs from a decision in the brief, with the reason;
- its most fragile assumption ("this plan assumes X; if not, Y"), with the task that tests it earliest;
- any premise the owner decided on at the brief that evidence since then contradicts.

Departures go under `## Departures from the brief` in PLAN.md (quick: in the `Plan` section), which verify reads with the criteria. Ask the owner for approval; a quick slice's plan is asked with its brief by default (brief step 4). Remarks that come with the approval are sorted as `files.md` describes under owner input after an approval. Then build runs without per-edit approvals.

**Done when** the owner has approved, PLAN.md is committed, and STATE.md says `Step: build`, `Next:` the first task, with a History line.
