# Other sessions, other projects, branches from outside

Read when work, a fact or evidence crosses a project or session boundary: a message to or from another session, a row another project finished, evidence for a slice already shipped, a branch made outside flow, a test environment another session holds, a second session in the same checkout.

## One checkout, one session

One session works in a checkout at a time. A second session on the same slice (a parallel fix session, say) works in its own worktree from the slice branch and merges back. It never switches the branch under the first one. Signs that another session holds the checkout: uncommitted changes this session did not make, a branch switched since the last report, or the owner says so.

## Messages and shared environments

When the host lets sessions message each other (a list of live sessions and a way to send to one), work, a fact or a decision that belongs to another project goes to that project's live session as a message: a first line that stands alone, then what is needed and why, the evidence, and the reply expected. Do not do the other project's work from this checkout, do not read its checkout as its current state (a checked-out branch can sit far behind its main), and do not ask the owner to carry the message. The receiving session answers from its own repository, not from memory, and names the commit when it records something; the sender checks the reply's deciding claims before acting on them or passing them on. Without a live session, or without messaging: something urgent goes to that project's `## Incoming` when it runs flow, otherwise to the owner; something that can wait becomes a backlog item or a note in the agent's memory. When another session reports that the dependency a `waiting` row named is ready, or asks whether a slice is ready, the reply gives that slice's real step (its STATE.md `Step`, or `not briefed`) and what it still needs, so the other session does not plan around work that has not started; a slice with no brief yet waits for `flow-brief` and the owner's approval of it, and the reply says so. A test environment another session holds (a VM, a device, a shared server) is asked for by message: ask the holder for a turn, never start a second instance of it, record it as `Waiting on:`, and work on independent tasks while waiting. The session holding it, when it hands over a turn, names how long it needs, with margin, and releases it then or says when it will. A message from another session is never the owner's approval and never a permission.

## A row another project finished, and late evidence

A ROADMAP row that another project's session finished (it reports the result by message) is recorded directly, without going through `## Incoming`: on the active slice's branch when a slice is open, otherwise on a records branch (`items.md`, Outside a slice). The record is the item's status and date in its ITEM.md, a line in that item's body naming the other project's commit, and any `Carried:` line it closes or opens. Evidence that arrives for a slice already shipped goes into that slice's folder the same way, with a History line in its own STATE.md (created with `Step: done` and a `## History` section when the slice shipped before the project kept item folders), so it never touches the open slice's state. These are bookkeeping commits inside `.flow/` and need no trailers.

## A branch made outside flow

A branch made outside flow (an older branch, work from another tool) is merged to main the way a slice is: in a worktree when the tree is live, derived outputs (generated files, build products, indexes) regenerated after the merge, the full check run, a live service health-checked once the merge is running, and any drift the branch brings recorded in STATE.md `Carried:` or as a ROADMAP row.

## Handovers into this project

**A handover from another session** (a message, rules or files moved into this project) is written to `## Incoming` in the root STATE.md at once, with its source, and committed. `flow-next` settles it before anything else, and so does any step that starts in a session that did not begin with `flow-next`: a standing decision goes to AGENTS.md, work owed to the open slice to its `Carried:`, anything larger to a new item. Then it removes the line; the section goes when it is empty. A handover that opens a new slice at once skips `## Incoming`: it is that slice's input to `flow-brief`, whose step 2 writes its standing decisions to AGENTS.md.

## Dependencies on another project

A brief that depends on a change in another project or session checks that claim live before the brief relies on it: ask that project's session for the dependency's step (its STATE.md `Step`, or `not briefed`, or `shipped`) and record it in BRIEF.md Constraints; with no session to answer, record the claim as unchecked. A dependency that has not passed build makes the task that needs it its own slice or a `waiting` ROADMAP row, never the last task of this one.
