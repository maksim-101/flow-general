---
name: flow-brief
description: Requirements step of the flow method. Turns an idea, a research result or a request into an approved BRIEF.md (outcome, users, done criteria, size, risk) before any planning or code. Use when starting a project, a new slice of work, or when a change of scope sends work back to its requirements.
---

# brief

Settle what done looks like, for whom, and how big the work is, so `plan` and `build` never guess at intent. The brief is the contract every later step checks against.

Read `../flow-references/files.md` (relative to this skill's folder) once per session for the file layout, sizes and risk triggers.

## 1. Collect what is already known

In a project with a tracker, claim the issue first and name folder and branch as `../flow-references/tracker.md` says: they stand for `NN-<slug>` and `flow/NN-<slug>` below, and the root STATE.md and ROADMAP.md stay untouched. For a new slice, take its number and slug from its item folder, or, for work that has no item yet, the next free number (`../flow-references/items.md`). Create the slice branch `flow/NN-<slug>` from main and switch to it (in a worktree when the checked-out tree is live, see `files.md` Branch); every commit of the slice goes there. Then set the root STATE.md to `Slice: NN-<slug>`, create the item folder with its ITEM.md and its line in ROADMAP.md where they are missing (ROADMAP.md too, with its heading line), mark the item `active`, and write the slice's STATE.md with `Step: brief` and `Started:` set to the current UTC time, so the slice's numbers include this conversation; lines under ITEM.md `## Carried in` move to the slice's `Carried:`. Commit and push in separate commands (`files.md` Commits). A handover from another session that opens this slice is its input here and takes no `## Incoming` line. Re-entered (an amendment, a return from mockup or plan), brief stays on the slice branch, keeps `Started:` and resumes at the step STATE.md `Next:` names.

Read the project's `AGENTS.md`, the root STATE.md, `ROADMAP.md` and the item's ITEM.md if present, any research files, and the conversation so far. For work that has no item yet, search the parked ideas for one with the same outcome first (`items.md`); a match becomes this item. Read the `Lesson:` lines of the three most recently shipped slices (by their ITEM.md `shipped:` date), skipping `none`, and apply what still holds. Decisions already recorded are settled: build on them, never re-ask them. A choice that was only carried over from earlier work (a spike, an earlier slice, a memory note, a default that came with the code) is not a recorded decision: check it against what is on record now before building on it.

Name the problem precisely: what stands between today and the outcome, with numbers where they exist (too few real examples to learn from, a 2.5 s start on news pages, a manual step that takes ten minutes a day). A number taken from the item's `why:` or an earlier note is read again from its source first, since logs and records age out.

When the owner has named an outcome number for the part of the project this slice works in (in AGENTS.md or an earlier brief's Outcome; when unsure whether this is that part, it is), read `../flow-references/outcome-number.md` before choosing what this slice does.

Ask the questions that shape the architecture before any audition or mockup narrows the choice: one provider or swappable ones, one platform or several, local or hosted. A mockup round that compares options presumes this answer.

List the external accounts the slice will touch (API providers, stores, hosting) and check which ones exist, have a key in the secrets store and have credit, before any mockup, audition or task depends on them. Ask the owner only about the ones you cannot check yourself.

**Done when** you can list the decided facts and the genuinely open questions separately.

## 2. Close the open questions that change the outcome

For each open question, first try to answer it yourself: code, docs, a quick lookup, a small spike. A spike run before BRIEF.md exists files its notes under the slice's `research/` and its output under `evidence/`, keeps its probe patch there as evidence and deletes its throwaway worktree; the brief cites it as research. Ask the owner only what remains and only what changes the outcome or the size. Ask in one round where possible, with the host's question dialog; every option states what it changes and what it costs in plain terms; on a likely heavy slice, an option adding work says it may be split off after the brief's review. Before offering an option, check the runtime fact its effect rests on (that a job does not already retry, that a setting exists) wherever a log, the code or one command can show it, so no option the owner picks turns out to do nothing. Questions that can wait for a later slice are listed as open, not asked.

Questions the owner can only judge by seeing or trying (look, layout, flow, sound, how a state model behaves) are answered with `flow-mockup` on the draft step 3 writes, not with text options. This applies to every standard or heavy slice that has a user interface or `[judge]` criteria about one; a quick slice only when the owner asks. When the owner skips the mockups, the look goes under a `[judge]` criterion, judged at verify on a rendered board of the built result next to its reference.

Write every standing decision they make into the project's `AGENTS.md` at once.

**Done when** each open question is answered, deferred with a reason, or turned into a spike task.

## 3. Write the brief

`.flow/NN-<slug>/BRIEF.md` (quick slice: the `Brief` section of `SLICE.md`):

- **Outcome:** one or two sentences, stated as what someone can do afterwards, and, where the problem has one, the number that shows it is gone (bytes reclaimed per day, a start time, minutes saved), read now for the Problem and again at verify, where a `[check]` criterion names it.
- **Problem:** what limits that outcome today, with its numbers.
- **For whom:** who uses it and in what situation.
- **Done criteria:** numbered and observable. Tag each `[check]` (a test, command, render or browser run can prove it) or `[judge]` (only the owner can say: feel, look, sound, wording). State how each will be observed, and mark each `exists`, `adapt` or `new` against the current code or the upstream the slice builds on, so plan sizes the real work. When the slice changes what people get back, a `[check]` measurement feeds a `[judge]` decision, or a criterion adds an output, write the criterion as `../flow-references/verify-cases.md`, Criteria that need care, says.
- **Not in this slice:** what someone might expect that is deliberately left out. A line that moves work elsewhere names an existing item and, in the brief's commit, copies the work under that item's `## Carried in` as `NN brief: <work>`. Criteria folded in from another item (`items.md`, Folding an item into another) are done criteria or lines here.
- **Constraints:** platforms, budgets, deadlines, data that must not leave the machine, every standing rule a criterion touches (AGENTS.md, an earlier decision), quoted, and any dependency on a change in another project or session, checked live as `../flow-references/other-sessions.md`, Dependencies on another project, says.
- **Size and risk:** quick, standard or heavy, with the triggers that set it; the triggers also go to STATE.md `Risk:`, where review takes its security focus from. A slice estimated at the size limit (six tasks, or about two sessions) names that as a risk here, with the criterion to split off first should plan find the tasks larger; plan then splits that criterion into a `planned` item and says so in its approval question.
- **Open:** questions deferred to later slices.

If the work exceeds the size limits, split it: brief the first slice only, choosing the thinnest slice that delivers something usable end to end, and write the rest as items (`planned`, each with its ITEM.md and a line in ROADMAP.md; the briefed one `active`). Size and Risk are derived again for the slice that remains, in the brief and in STATE.md `Risk:`, since a trigger can leave with the split.

## 4. Get the approval

Open with the approval asked and what follows from a yes (a quick slice: both approvals). Then show the owner the brief, outcome and done criteria first, and the chosen mockup screenshots where there are any. Ask for approval; edit until they give it. A heavy brief gets an independent review (an outside-model consultation, or a fresh agent given the brief and the problem only), and so does a standard one when the owner asks for it; the review finishes and its findings are disposed before any approval question goes out, one bundled with a mockup choice included. Its findings and their dispositions go under `## Review` at the end of BRIEF.md, each finding's load-bearing claim checked against its source (code, document, data) before it changes the brief; the approval message names the edits it led to. Remarks that come with an approval are sorted as `files.md` describes under owner input after an approval. A quick slice asks for the brief and plan approvals at once, by default: `flow-plan` runs through its step 3 on the draft brief first (routes compared in step 2 as always; its step 4 is for heavy slices only), then the `Plan` section is shown with the brief and the question says that both are asked; the owner can still answer them apart. They are asked apart when the plan departs from something in the brief or has a run with a ceiling. A joint approval ends as plan's Done when says (`Step: build`).

**Done when** the owner has approved it explicitly, every `brief:` line in `Carried:` is a done criterion or a `Not in this slice` line and removed, the brief, the item and AGENTS.md changes are committed, and STATE.md says `Step: plan` (or `Step: build` after a joint approval of a quick slice, as plan's Done when says), `Waiting on: nothing`, with a History line.
