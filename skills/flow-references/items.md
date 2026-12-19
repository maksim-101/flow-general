# Work items, ROADMAP.md and ARCHIVE.md

Read before a step creates an item, changes its status (marking it `waiting` included), edits ROADMAP.md or ARCHIVE.md, or takes a new number.

## ITEM.md

Every work item has a folder `.flow/NN-<slug>/` with an `ITEM.md`, from the first idea on; the brief, the plan and the rest join the same folder when the item becomes a slice:

```
---
id: NN
title: <slug>
status: idea | planned | active | waiting | shipped | dropped
size:                     (quick | standard | heavy, set at brief)
assignee: none            (a handle or `agent`, never a name or an email address)
created: <date>
why:                      (one line: what it is worth, what makes it urgent, what it unblocks; written when it becomes planned)
waiting_until:            (a date, or `event: <what> | recheck: <date>`; only with status waiting)
shipped:                  (date and version, set by ship)
links:
---
# <the outcome in one line>

<what is known so far: the request, the reason for waiting or dropping, pointers to research>

## Carried in             (only while something waits: items an earlier slice or a folded item left for this one)
- NN <step>: <item>
```

Status lives only in ITEM.md, so no second list can disagree with it, and `.flow/` is the project's one backlog: nothing planned or parked is kept in another list beside it (`adopt.md` beside this file, 4, closes an earlier one). `idea` is parked work that `flow-next` never offers as next and no session reads unless it is relevant: it has no ROADMAP.md line, and a step finds ideas by searching their titles and outcomes (list the ideas with `git grep --untracked -l "^status: idea" -- ":(glob).flow/*/ITEM.md"`, then search those files with `git grep --untracked -i -l "<word>" -- <the listed files>`) when a brief starts or the owner asks what is parked. Before a new item is created, that search runs for an idea with the same outcome; a match becomes the item, with its body extended, so the same work is never listed twice. `brief` writes `planned` items and marks the briefed one `active`; `ship` marks it `shipped`; an item the owner drops is marked `dropped`, with the reason in its body, by whichever step learns it. The open items and their statuses: `git grep --untracked -E "^status: (planned|active|waiting)" -- ":(glob).flow/*/ITEM.md"`; the ideas are counted, not listed: the lines `git grep --untracked -l "^status: idea" -- ":(glob).flow/*/ITEM.md"` prints.

## Waiting items

An item that must wait (data to accumulate, a change in another project) is marked `waiting` with `waiting_until` by the step that learns it. What it had reached is recorded in its own files. The root file goes back to `Slice: none`, and the slice's STATE.md keeps its step for the day it resumes. Once the date has passed or the event shows in the files, `flow-next` names the item as due. It becomes `active` again when the owner picks it up.

An open slice the owner parks, as `waiting` or back to `idea` (an `idea` loses its ROADMAP.md line), keeps its slice STATE.md at its step with a `Next:` for the day it resumes, and the root file goes back to `Slice: none`. When the branch holds records only, it is merged to main and deleted as a records branch is (Outside a slice); when it holds code, it is pushed and kept, and the item's ITEM.md names it.

## Dropping an item

An item the owner drops is closed `dropped` on main with the reason in its body, and its ROADMAP.md line goes. When it had a slice, push the slice branch so its records survive, settle its large ignored data (`ship-cases.md`, Ignored data), then remove the slice's worktree (`git worktree remove`, never `--force`: untracked files it refuses on go to the owner) and delete the local branch (`git branch -D`; for a shipped item's leftover worktree, after `git merge-base --is-ancestor <branch> main` exits 0); a root `Slice:` line naming it becomes `Slice: none`. A folded item (below) is dropped the same way.

## Outside a slice

A change that belongs to no open slice and alters nothing the project runs or ships goes on a short branch `flow/NN-<slug>-records` from main, named for the item it concerns (`flow/<topic>-records` when it concerns none), created in a command of its own and in a worktree when the tree is live. The item's later records use the same name again, its ending unchanged: the merged branch's remote copy fast-forwards on the push. That covers a change to records alone (an item parked, re-sorted or corrected, a `Carried:` line, evidence that arrives late) and research or measurements the owner approved outside a slice, kept as documents in the item's folder under `.flow/` or where the project keeps its research. An audit has its own branch (`audit` step 1). The branch is pushed and merged to main the way `ship` step 3.1 merges a slice branch, without that step's full check, since nothing that runs changed, and is deleted as step 3.4 does. Commits inside `.flow/` need no trailers; one that touches a document outside it carries `Verified: docs only, read against <commit>` (`files.md` Commits). nothing checks the commits or the push of this branch automatically, so the limit is the session's to keep: a change to code, configuration or a document the project ships is a slice or `flow-small`, never this. While a slice is open, that slice's records go on its own branch, and so does a row another project finished (`other-sessions.md`). Records of another item that arrive while a slice's branch is checked out (owner input for it, a carried check it owed) go on that item's own records branch, never on the open slice's.

## Folding an item into another

An item whose work goes into another is closed `dropped` with `folded into NN` in its body; a folded ARCHIVE.md row gets `dropped: folded into NN` on its line. NN is an open item with an ITEM.md; an idea it is folded into becomes `planned`, with a `why:` and a ROADMAP.md line. In the same commit the folded item's outcome and open criteria are copied under `## Carried in` of NN's ITEM.md as `MM brief: <criterion>`, MM being the folded item's number. When NN's slice is already past brief, they go to its STATE.md `Carried:` instead, as `MM <the slice's current step>:`, and become an amendment (`owner-input.md`, the Amendment bullet) or a `Not in this slice` line. NN's brief takes each as a done criterion or as a `Not in this slice` line naming the existing item that now holds it (made `planned` if it has none), and removes the line once taken; a criterion left out without such a line is a brief that is not done.

## ROADMAP.md

`ROADMAP.md` is the order only: the folder names of the open items (`planned`, `active`, `waiting`), one per line, in the order they should be worked; ideas have no line. A `## Ideas` section left from before flow 0.10.5 is removed by the next step that writes ROADMAP.md; the items keep `status: idea`. The order follows the items' `why:` lines; a step that moves an item up or down says why in its History line. Its first line says what it is, for a reader who does not know flow: `# Open items in working order, one folder per line; each item's status and outcome are in its ITEM.md`. It carries no status and no outcome. `ship` removes the shipped item's line. Where a skill says a ROADMAP row, it means an item: its folder with ITEM.md and, while it is open, its line in ROADMAP.md.

## ARCHIVE.md

A project that kept its history in another form before it had item folders (a migration's shipped phases, a roadmap table from before flow 0.9.0) keeps the closed rows that have no folder as lines in `.flow/ARCHIVE.md` under `## Rows before the item folders`, below a first line `# Archive: rows and history from before the item folders; not the live roadmap`, so new numbers read on from them. Rows copied from an existing table stay verbatim; an adoption writes one fresh short line per unit with its status word as `adopt.md` beside this file, 2, defines them. One that waits on someone outside (a review by another person, a deploy) becomes a `waiting` item with the open things named, and one whose own review left findings open is carried in at fix (`adopt.md`, 3); open owner checks on shipped work become root `Carried:` lines owed to it. ARCHIVE.md also holds an adoption's inventory under `## Inventory at adoption <date>` (`adopt.md`, 4).

## Numbers

An item's number is its ID, fixed when its folder is created: a new item takes the next free number above every folder and every ARCHIVE.md row (the next whole number above the highest whole number in use, when kept numbers carry decimals such as `06.1.3`), wherever it goes in the order, and nothing is renumbered, since branches, folders and messages carry the number.
