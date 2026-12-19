---
name: flow-verify
description: Verify step of the flow method. Proves each done criterion of the brief with evidence (tests, renders, browser runs, live responses), hands the owner only the judgment items, and records their sign-off. Use after review, after fix, and before telling the owner anything is ready to test.
---

# verify

Check the result against the brief, not against the plan. Run every machine-checkable check yourself, so the owner only judges what needs their eyes and ears.

Read `../flow-references/files.md` (relative to this skill's folder) once per session. Paths starting `../flow-references/` below are relative to that directory too.

## 1. Gather evidence for every `[check]` criterion

Every gate under the project AGENTS.md `## Working rules` that applies to this slice needs its own evidence row in VERIFY.md. Before gathering it, read `../flow-references/verify-cases.md`, Project gates, for how far a gate reaches and when its evidence is regenerated.

**The owner's first run.** When the slice touches installation, setup or first use, one check runs from a clean install through the real UI only (no debug pages, imports or preset keys), the way the owner will meet it.

**Cases.** Before the first run it applies to, read the matching section of `../flow-references/verify-cases.md`:

- a long or real-time run, or a criterion with a completeness bound: Long runs;
- a test environment other sessions also use: Shared environments (awaiting its turn: one `Waiting on: host:` line, written once; queue changes uncommitted);
- keys or passwords in a test environment: Keys;
- a check that cannot run on the target, runs on the owner's machine, changes what the owner sees or writes the clipboard; a host state only the owner can set; a setting written for a run; a screenshot or audio check; any refusal from the host's resource gate; whether a test environment can produce every input: Test environments and substitutes;
- a failing start path, an instrument several writers share, state the whole system shares (clipboard, front app, focus), captures, or output written inside a test environment: Instruments;
- evidence gathered before a later commit, a rerun, or an instrument changed during verify: Older evidence and reruns;
- a timing measurement, an evidence file a host hook withholds, or a probe that would print data: Evidence hygiene.

Start with STATE.md `Carried:`. Every `verify: redo criterion N` item means that criterion's existing evidence is stale and is gathered again. Every part review recorded as `not reviewed` is named among the owner's items. A commit on the slice still carrying `Verified: not yet` leaves its criterion without evidence until the run it waits for has passed. Each criterion is read with its amendments and PLAN.md's `## Departures from the brief`. A check an amendment names as changed is redone with the new expectation.

**Order of runs.** Cheap checks come first: the criteria the project's check command or a targeted test proves, and, where step 2 applies, the fresh verifier on the evidence gathered so far. Costly runs (in the isolated test environment, on a device, a long or real-time run, a paid service) follow once nothing those checks found can still change the code they run through. A gap that needs a code change goes to `fix` first, and the costly run follows the fix, so it runs once. While the environment a costly run needs is broken or held by another session, gather the criteria that do not need it.

Pick the instrument by what the criterion is about:

| Criterion is about | Instrument |
|---|---|
| logic, data, CLI output | the project's check command or a targeted test, in a form that names each failing test; save the output; a test `Baseline:` names as failing proves nothing either way |
| rendered HTML, PDF, layout, mobile | the headless render check |
| a UI flow, a browser extension, a native app, a web app in a real browser | the UI pre-run, inside the isolated test environment (`../flow-references/host.md` says what to tell it) |
| a local web app's logic, no visible browser needed | the web-app test tool |
| a deployed service | a live request whose body content is asserted, not only the status |
| a scheduled or unattended job (launchd, cron, Windows Task Scheduler, a systemd timer, a queue worker) | one run started by the scheduler itself, read back from the job's own log (`verify-cases.md`, Scheduled jobs) |

When a check cannot run on the target, record a substitute explicitly: `substitute: <what was run instead> — target cannot <reason>`. A substitute is not live evidence; list it among the owner's judgment items.

A live check of a start or entry path (load, launch, first read, reload) runs at least three times. After each run, check that the instrument recorded it (the log has new lines, the file grew, the capture holds the run) before reading the result.

A criterion that says something never happens or holds to the end is proven over its whole span (`verify-cases.md`, Whole span).

Save each piece to `.flow/NN-<slug>/evidence/` under a name that says which criterion it proves, and record in it the commit the run was on. Evidence is never relabelled or edited by hand for a later commit. It is regenerated from a real run, or kept under the rule for evidence older than a later commit (`verify-cases.md`, Older evidence and reruns). Durations carry their unit (`16m41s`, `1001 s`), never a bare `16:41`. A sentence in VERIFY.md or FIX.md that says what a run showed names that run (its evidence file or log). A sentence with no run behind it says `inferred` or `untested`. A failing check counts only after its matching lines are read (a substring hit is not a failure). A criterion that fails goes to `fix`, then comes back here.

Evidence must not come from anything tuned on the same cases: a rule, threshold or prompt written from evaluation misses makes those cases in-sample. When a combination carries the result (a model plus rules, a cache plus a fallback), measure each part alone too. Evidence files and VERIFY.md carry repo-relative paths, the home path written as `~` (the owner's message carries the `file://` links), placeholders for hardware identifiers (display or device UUIDs, serial numbers) and no interpreter headers (`pytest --no-header`).

**Done when** every `[check]` criterion has an evidence file and a pass or fail, is voided by a recorded owner decision, or is left for after landing (step 4).

## 2. Confirm with a fresh agent (heavy, 5+ criteria, or a criterion about content)

Spawn a fresh verifier with an explicit model (the model `host.md` names for this step), handing it the brief's criteria and the evidence paths only. It returns true, false or inconclusive per criterion, with the line that shows it. Inconclusive counts as failed: gather better evidence. A clause step 1 recorded as a `substitute:` is not inconclusive for want of the target: the verifier says whether the substitute shows what it claims (step 1 lists it for the owner).

On a slice of any size, a criterion about whether content is correct (a document, data, research claims, a translation), or one with several clauses, goes to the fresh agent too. Instruct it to name the clause or claim the evidence does not prove.

Resolve a disagreement with the agent by looking again, not by majority. Recheck every false verdict in the main loop before recording it, by reading the line it cites; for content and multi-clause criteria, recheck every true verdict as well. Its flags are settled in the main loop and never become questions for the owner. A defect it finds goes to `fix`; a small one (a wrong test case or document sentence, no criterion or scope changed) may be fixed inside verify: a FIX.md row (cause), its test (if any) seen failing first, the full check rerun, its own commit. Then the fresh agent runs once more on that criterion with the new evidence; assertions added for the defect do not close it alone.

## 3. Write VERIFY.md and hand over

`.flow/NN-<slug>/VERIFY.md` (quick: the `Verify` section of `SLICE.md`) holds a table of criterion, evidence and verdict. Below it come the `[judge]` items for the owner, and any `[check]` only the landed slice can show (`owner-input.md`, Answers at verify). Each names what to look at, the setup the owner does first, where the evidence is, and the build or version identifier under test. Where a chosen mockup exists, put the screenshot of the built result next to the mockup's screenshot. For heavy slices, the list also names the risky paths the owner should click through. A UI that presents generated cases, and an item that asks for a decision from numbers, take the shape `verify-cases.md`, Judgment items, gives.

Each FIX.md item marked `options to owner` is listed as a choice item with its options, limits and default; the option the owner picks goes to `fix` as a fix item. Every item that asks the owner to choose follows `verify-cases.md`, Judgment items, for its default and options, and so does every item that asks the owner to listen to, read or compare samples.

**A new multi-step UI** gets the screenshot check of `verify-cases.md`, Judgment items, before the hand-over.

Then tell the owner the slice is ready for their judgment, with the list. Only now, never earlier. Set STATE.md to `Step: verify`, `Waiting on: the owner: judgment items`.

## 4. Record the answer

When the owner answers, in this session or a later one, the answer goes under STATE.md `## Decisions` first (`files.md` STATE.md), then:
- an `options to owner` item, answered or taking its default, goes back to FIX.md as a fix item and runs `fix` before `Step: ship`; only a deferral (below) carries it unfixed;
- findings → write them to FIX.md and run `fix`; after a fix round on the owner's findings has already returned here, later scope items and a finding that reverses the outcome go as `../flow-references/owner-input.md`, Answers at verify, says;
- sign-off → add `Signed off: <date> <items>` to VERIFY.md, commit, and set `Step: ship`. A sign-off that also decides something for later slices (a route, an order, a target) is a standing decision: it goes into AGENTS.md and onto the ITEM.md of the items it changes, and the Signed off line names both;
- go-ahead without answers → the owner moves on without answering every `[judge]` item: `owner-input.md`, Answers at verify; one on a risk trigger's path or that an irreversible deploy depends on waits for an answer;
- deferral, voided check, check after landing → `owner-input.md`, Answers at verify.

**Done when** every `[check]` criterion passes, is voided by a recorded owner decision or is left for after landing, VERIFY.md is committed, and STATE.md has a History line and either waits on the owner or says `Step: ship` or `Step: fix`.
