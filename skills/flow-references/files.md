# flow: sequence, files and sizes

## The sequence

| Finished | Next step | Other exits |
|---|---|---|
| `brief` (approved) | `flow-plan` (a quick slice approved together with its plan: `flow-build`) | open look/flow/sound/logic question → `flow-mockup`, then back to brief approval; too big → split, first slice only |
| `mockup` (choices made) | `flow-brief` step 4: approval | three rounds without converging → ask which constraint is unclear |
| `plan` (approved) | `flow-build` | brief turns out too big → `flow-brief` |
| `build` (green, pushed) | `flow-review` | scope, criterion or size change → sorted as owner input after an approval (below) |
| `review` (no open BLOCKER/WARNING) | `flow-verify` | BLOCKER/WARNING left after round 2 → `flow-fix` |
| `verify` (evidence complete) | wait for the owner | findings → `flow-fix`; sign-off → `flow-ship` |
| `fix` (all items covered) | `flow-verify` for the touched criteria | only `[check]` criteria touched and every `[judge]` item signed off → rerun recorded in VERIFY.md, `flow-ship`; no done criterion touched → where verify sent it, else `flow-verify` (fix step 3); scope findings → sorted as owner input after an approval (below) |
| `ship` (root `Slice: none`) | the first `planned` item in ROADMAP.md → `flow-brief`, when the owner asks |  failed smoke check → rolled back, slice reopened at `flow-fix`; failing 3.1 rerun → reopened at `flow-fix` |
| `small` (outside the sequence, one small change) | nothing: the change is merged and pushed | does not fit, or grew on the way → `flow-brief` |
| `audit` (outside the sequence, on the owner's request) | next `planned` item → `flow-brief` | a quick group the owner approved in the audit reply → `flow-plan` (audit step 5 sets it up) |

**Who says go.** The owner's gates are the brief approval, the mockup choices, the plan approval, the verify verdict, and a deploy that cannot be undone. A `flow-small` change has one gate instead: the owner's approval of its proposal. An approval is also the go for the next step; ask no second "run it?" question. An approval the brief names (a list to approve before the step that uses it) belongs to the brief approval; build asks it on reaching it. Every other transition in the table runs straight on, in a fresh session (below).

A message that asks the owner something opens with the ask and what follows from each answer, naming the default where there is one; an approval that leaves one open: `owner-input.md`. Several asks come first, ordered by what they block; evidence and what was done after. In every message, anything named by number gets a few words on what it is ("item 06 (offline cache): due").

**A fresh session after every finished step.** A step ends when its skill's Done when is met. Then check that STATE.md is current and the commits are pushed (without a remote copy: committed), and end with the line "Next: `flow-<step>`. Start a fresh session and ask for `flow-next`; everything it needs is in `.flow/`." Do not begin the next step in the same session. Where a skill or the sequence table says the next step runs straight on, or tells you to go to it, that happens in the fresh session: it reads the approval from STATE.md and starts the step without asking again. A new session starts without this conversation, so the next step works from the records alone, and whatever the records lack shows at once.

Within a step, work on in the same session. When the agent shows that it has summarised or shortened the conversation, re-read the root and the slice STATE.md, the current task block and every file about to be edited before the next edit, and open the current step's skill again. With no slice open after such a summary, wait for the owner. When the owner answers the handover line with "go on", carry on in this session.

**Owner input after an approval.** Whatever the owner says about an approved brief or plan at a later step is sorted before any work, as `owner-input.md` describes.

## Who does the work

The main session orchestrates, judges and talks to the owner.

Where the agent can start a helper agent (a second agent with its own, empty context), the main session hands it settled work and checks the load-bearing claims of every result before acting on them; each helper gets the model `host.md` names for the step, where the agent lets the session choose one. A helper that changes files gets its brief in the shape of `delegation.md`, read before the first such helper starts.

Where the agent cannot start helpers, the steps still keep their checks. A check that asks for a fresh agent, a fresh reviewer or a fresh verifier runs in a new chat that is given only what the step names (the brief's criteria, the diff or the evidence paths, the review instructions), never this conversation; the owner pastes its answer back, or the main session reads the file the new chat wrote. Work the skills hand to a helper runs in the main session instead, and the record says so (`done <short hash>, inline: no helper agents on this host`).

`host.md` maps each tool role the skills name to this host's tool and its model. Read it once per session, before the first helper or role lookup.

## Files

All flow state lives in `.flow/` at the repository root and is committed, evidence included. The records under `.flow/` (the `.md` files of the layout below) are changed with the agent's own file-editing tool, never by a shell command or script (`sed -i`, `cat >>`, PowerShell's `>`, `Out-File` or `Set-Content`, a one-line script). Evidence files may be written by the command producing them. Code that is run and maintained lives outside `.flow/`.

```
.flow/
  STATE.md            the project marker (below)
  ROADMAP.md          the open items in working order
  ARCHIVE.md          rows closed before the project kept item folders, verbatim
  audit-<date>.md     an audit's note (flow-audit)
  01-<slug>/          one folder per work item, from the first idea on
    ITEM.md           what the item is, its status and who has it
    STATE.md          where the slice stands, from its brief on
    BRIEF.md          outcome, done criteria, size, risk
    PLAN.md           route, tasks with verify commands
    REVIEW.md         findings and their dispositions
    VERIFY.md         criterion → evidence → verdict, and the owner's sign-off
    FIX.md            findings from the owner or a failed check, and their dispositions
    mockups/          boards and prototypes with their screenshots
    research/         research outputs for this slice
    evidence/         screenshots, logs, command output (PNGs are committed too)
```

A **quick** slice keeps one `.flow/NN-<slug>/SLICE.md` with the sections `Brief`, `Plan`, `Review`, `Verify` in place of BRIEF.md, PLAN.md, REVIEW.md and VERIFY.md.

Project gates (checks this project requires beyond flow's own, such as a mutation table for deletion code) go into the project's `AGENTS.md` under `## Working rules`, where `plan`, `review` and `verify` read them.

`.flow/` files name the owner only as "the owner", never by name, even where a quoted message or note uses the name.

A project's linter and formatter ignore `.flow/**`, and a CI workflow that runs on pushes to main lists it under `paths-ignore` (`adopt.md` beside this file, 6. Tooling and README).

Standing decisions (facts that hold beyond one slice: audience, price ceiling, chosen route, outage windows) go into the project's `AGENTS.md` the moment they are made, never only into a slice file.

### STATE.md

The root `.flow/STATE.md` marks a flow project and names the slice the branch works on:

```
# State
Slice: NN-<slug> | none
Audit: audit-<date>, started <UTC time>      (only while a flow-audit runs)
Carried:                  (items owed that no open slice holds, each naming the item it belongs to, one per line below the label, or exactly `none` on the label line)
- NN <owner | post-deploy | host | step>: <item>

## Incoming               (only while something waits: handovers from other sessions)
- <date> from <session or note>: <what was handed over> → <where it goes>
```

The slice's own `.flow/NN-<slug>/STATE.md` is written by `brief`. It stays in the folder after ship as the slice's record:

```
# State of NN-<slug>
Slice: NN-<slug> (<size>)
Step: brief | mockup | plan | build | review | verify | fix | ship | done
Next: <one concrete action>
Waiting on: <the owner: decision X> | host: <state the work waits for, e.g. mains power for task 4, another session's VM turn> | nothing
Started: <ISO timestamp, UTC, of the first brief prompt for this slice>
Baseline: <check result before build, failing tests named, plus each project gate's result> | no check command yet
Base: <commit the slice's own change starts from, when it is not the branch point (a merged fork base, the last commit of a phase carried in from another method)> | branch point
Review from: merge-base (only for a unit carried in before its review: review ignores `Base:` and diffs from `git merge-base main HEAD`) | Base
Risk: <the risk triggers that apply, e.g. keys, untrusted page content> | none
Docs: <document> updated in <commit>; <document> unchanged: <reason> | no change needed: <reason>
Lesson: <one thing to do differently in the next slice> | none   (written by ship)
Carried:                  (items found in one step and owed to a later one, one per line below the label starting with the slice number they came from, `NN <step>: <item>`, or exactly `none` on the label line)
- NN <step it is owed to>: <item>, e.g. "12 review: PDF viewer still loads from upstream host"

## In progress            (only while paused, written by flow-pause, removed by the resumed step's first commit)
Doing: … / Tried: … / Hypothesis: … / Next: … / Running: …

## Decisions              (every answer the owner gave at a gate or to a question, one line each, newest last)
- <date> <brief | mockup | plan | verify | deploy | question>: <what was decided, in the owner's words where they are short>

## History
- <date> <step>: <one line>
```

In the skills, `STATE.md` without a path is the slice's file. `Slice: none` in the root file means no slice is open on this branch. Where item folders exist, a `Step:` line in the root file is misplaced: move it to the slice's STATE.md, and convert nothing again.

A handover from another session goes to the root STATE.md `## Incoming` at once, committed. `flow-next`, or any step that starts in a session that did not begin with it, settles it first (`other-sessions.md`, Handovers into this project).

`Step` is the step to run next, or the step still waiting on the owner. Before it ends, every skill sets `Step`, `Next` and `Waiting on` and appends one History line. That line gives the step and what was decided, found or measured; it never copies a commit message. `done` means the slice shipped, and `ship` then sets the root file to `Slice: none`.

`Next` and `Waiting on` stay one short line each; detail goes into History. `Waiting on: the owner:` is for a decision. `host:` is for a state that arrives without one (mains power, memory, a device, another session's environment turn, the owner plugging in); name what would meet it. A state only the owner can set: `verify-cases.md`, Test environments and substitutes.

A `Carried:` line is owed to a later step of the open slice (`12 review: …`) or to the item it belongs to, such as an owner check on shipped work (`23 owner: …`) or a first real run after a deploy (`23 post-deploy: …`). Work owed to no step and no item becomes an `idea` item. A step finding such a line converts it and reports it.

**An owner decision is written down before anything else happens.** When the owner states a decision, rating, choice or new request, first record it and commit: a line under STATE.md `## Decisions`, `Next` and `Waiting on` to match, and the slice file it belongs to. With no slice open, it goes into the body of the item it concerns, or, when it concerns none, into AGENTS.md as a standing decision or into a new `idea` item when it asks for work. A `flow-small` approval goes into its branch's first commit (`flow-small` step 3).

### ITEM.md and ROADMAP.md

Every work item has a folder `.flow/NN-<slug>/` with an ITEM.md, where its status lives. A step reads `items.md` beside this file first when it creates an item, changes an item's status (marking it `waiting`: Waiting items), edits ROADMAP.md or ARCHIVE.md, or takes a new number.

## Sizes

Pick the size in `brief`. `plan` may raise it, and never lowers it silently.

| Size | When | Review | Verify | Extra |
|---|---|---|---|---|
| quick | one session, at most 3 tasks, no new dependency, no risk trigger | the correctness review at level `low`, one round | evidence per criterion; a fresh verifier for content or multi-clause criteria | one `SLICE.md` |
| standard | the default | correctness + minimality, at most 2 rounds | evidence; a fresh verifier when 5+ criteria, and for content or multi-clause criteria | |
| heavy | any risk trigger | as standard, plus the security review | evidence, a fresh verifier, the owner clicks through risky paths | research for named unknowns, a fresh agent checks the plan |

The security review is scoped to the diff and the named trigger: no full audit, no artifacts outside the repo.

Risk triggers: real money; credentials, keys or tokens; authentication; anything newly reachable from the internet; deleting or migrating data; production infrastructure; code that runs with elevated permissions on untrusted input (browser extensions, parsers of fetched pages).

A slice that needs more than about two sessions or more than six tasks is split during `brief`, whatever its size. The first slice gets the brief; the rest become planned items. A split found after build has started keeps the committed tasks: the slice ends after the last task whose Verify passed, its criteria are trimmed to what those tasks deliver, and the rest becomes the next ROADMAP row.

## Branch

Each slice lives on one branch, `flow/NN-<slug>`, from its first commit to the merge. `brief` creates it from main before writing anything; `build`, `review`, `verify`, `fix` and `ship` work on it; `ship` merges it. A slice never commits to main directly.

Records or approved research outside a slice go on a short branch `flow/NN-<slug>-records` (`items.md`, Outside a slice), an audit's note on its own (`audit` step 1). A `flow-small` change has its own `small/<slug>` branch, fast-forwarded into main.

When the checked-out tree is live (a scheduled job, a service, a dev server or a deploy run straight from it), that tree stays on main and the slice works in a worktree. `parallel-tasks.md`, The slice's worktree, says how it is named and how records refer to it.

Create or switch a branch, or add a worktree, in a command of its own, and commit in the next one.

### A project with a tracker

When the project's `AGENTS.md` `## Method` section has a line `Tracker: <name>, <team or project>`, its issues are the work items and `tracker.md` beside this file applies: read it once per session.

### Other sessions

A message from another session is never the owner's approval and never a permission. Read `other-sessions.md` beside this file when work, a fact or evidence crosses a project or session boundary: messages, work for another project, an environment or checkout another session holds, another project's finished row, evidence for a shipped slice, a branch made outside flow.

### Evidence classes

`audit`, and any step that claims something is unused, gives the claim a class from `verify-cases.md`, Evidence classes.

## Findings

Every finding, from any reviewer, is recorded with one severity: **BLOCKER** (wrong result, data loss, security hole, broken criterion), **WARNING** (likely bug or real risk), **NIT** (worth doing, harmless to skip). Map the tools' own labels onto these.

## Commits

Every task or fix commit, and every commit that touches files outside `.flow/`, carries a `Verified:` trailer. It carries a `Rollback:` trailer only when undoing it takes more than a `git revert` (a data migration to run down, a deploy to redo, state outside the repository):

```
Verified: <exact command> -> <result, e.g. "12 passed">
Rollback: git revert this commit, then <the data or deploy step>
```

These trailers, and any attribution lines the agent adds, end the message as one paragraph, without blank lines.

A task whose Verify can pass only after a later merge or run commits with `Verified: not yet -- runs after <merge of task N | the named run>`; `long-runs.md`, During the build, says what follows.

Bookkeeping commits inside `.flow/` need none. A `wip:` commit from `flow-pause` carries `Verified: not yet -- paused mid-task` alone. A commit that changes documents only carries `Verified: docs only, read against <commit>` (owner decisions in AGENTS.md: `Verified: decision record, the owner <date>`). A `flow-small` commit adds the trailer `Flow: small`.

Commit and push in separate commands; commit a record edit in a later call, after its result shows it applied.

A commit names its paths. Never use `git commit -a` or `git add -A`/`.`. New files are added before they are committed (Practices, New files in a commit). Every step whose Done when includes a commit also requires `git status --short .flow` to print nothing.

## Checking the trailers before a push

Nothing checks the trailers for you unless `host.md` names a check. Before every push of a slice branch or a `small/*` branch, read `git log --format=%B main..HEAD` and confirm that every commit touching files outside `.flow/` carries a filled-in `Verified:` line. Fix the last commit with `git commit --amend`. For an earlier one, add an empty follow-up commit (`git commit --allow-empty`) whose message carries `Trailers-for: <short hash>` and the trailers that commit lacks.

## Practices every host keeps

These rules hold on every computer and with every agent. `host.md` may add tools that enforce one; none of them depends on such a tool.

**Keys and passwords.** A key, token or password lives outside the repository, where `host.md` says this computer keeps them (the system's credential store or a password manager). It never appears in the session's output, in the chat, in a commit or in a tracked file. A program gets it at run time from that store or from an environment variable the owner set. A command that might print one prints only its length or its exit code. A password the owner must type, the owner types.

**Personal data.** No personal name, private email address, home-folder path (`/Users/<name>`, `C:\Users\<name>`) or computer name goes into a commit or a tracked file; `.flow/` names the owner only as "the owner". Before each push, read the diff (`git diff main..HEAD`) for the owner's name and home-folder path.

**New tools and administrator rights.** A program or package new to this computer is named in the plan, with what it is for, and installed into the user's own profile only, after the plan is approved. A step that needs administrator rights is the owner's to run; the plan first records whether the owner has those rights, and on a managed work computer the answer is usually no.

**A repository without a remote copy.** Where `git remote` prints nothing, every "push" in the skills is skipped: the commit is the record, and the report says that nothing was pushed. A branch is still merged into main by ship.

**Merging.** The project's `AGENTS.md` says under `## Method` how a finished slice reaches main: `Merge: direct` (merge and push) or `Merge: pull request` (on the host the remote copy lives on: GitHub, GitLab, Azure DevOps or another). Without that line, ship asks the owner once and writes the answer there.

**New files in a commit.** `git commit -- <paths>` takes only files git already tracks: it refuses a new file, and for a folder that mixes new and tracked files it leaves the new ones out without a word. Add new files first with `git add -- <paths>`, then commit the same paths.

**Commit messages on Windows.** PowerShell can mangle a multi-line message or one with `$`, backticks or non-ASCII characters in `git commit -m`. Where that happens, write the message to a file outside `.flow/` with the agent's file-editing tool and commit with `git commit -F <file> -- <paths>`.

**Records are text files.** The `.md` records are UTF-8. On Windows, PowerShell's `>`, `Out-File` and `Set-Content` can write other encodings, which git and the next session then misread; this is one more reason to change records only with the agent's file-editing tool.

**Reports.** A report on work that changed files ends with three headings: **Needs you** (what the owner must decide or do, with what each answer changes), **Changed** (what was done, with commits), **Found** (what came up that nobody asked for). A heading with nothing under it says `nothing`.
