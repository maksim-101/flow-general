# The architecture document

Read this at an adoption's step 6, and when a plan is written in a project that has an architecture document or qualifies for one.

## What it is

One file, `docs/ARCHITECTURE.md`, describing the system as it stands, for whoever maintains it next; a project that already keeps such a description keeps its own place and name, and the README links to it in one line. It follows the sections of arc42 (the open template for architecture documentation) and fills only those with something to say: goals and quality requirements, constraints, context (who and what the system talks to), solution strategy, building blocks, runtime (the scenarios that matter), deployment (what runs where), cross-cutting concepts (error handling, security, configuration), decisions, risks and technical debt, glossary. Every statement is checked against the code when written; a diagram goes in as text (Mermaid) where it shows what prose does not.

The decisions section is an index: one line per decision that holds beyond its slice (a route chosen, an owner decision, a standing rule), with its date and a link to a path on main where it was made (the slice's PLAN.md or STATE.md under `.flow/`, the AGENTS.md rule, ARCHIVE.md). The reasoning stays at the link.

## Which projects get one

A project with two or more parts that run on their own (a service and its client, a scheduled job and the store it writes, several processes), or one deployed to a machine other than the one it is built on (a server, a device, a store). A single script, a command-line tool or a document project gets none. The session judges and states its call where the owner reads it (the adoption report, the plan's approval message). The owner's no goes under AGENTS.md `## Working rules` as one line with its reason, and then nothing here applies.

## How it comes in

- **Adoption** writes it in the setup commit, from the code and the records steps 0 to 2 read, and the adoption report names it beside the inventory, so the owner's approval of the inventory covers it; a no removes it before the merge.
- **A new project** gets it from the first slice that builds a second running part or a deployment: that plan has a task create it (or names it in a task's `Files:`), and the `Documents:` line points to that task.
- **A project already on flow** that qualifies, has none and has no recorded no: the next plan's approval message says so in one line, once, and offers an item for it (a quick slice); the item is created only on the owner's word, and a no is recorded as above.

## Keeping it true

From then on it is on every plan's `Documents:` line. A slice that changes the building blocks, the deployment or a cross-cutting rule, or makes a decision that holds beyond it, updates it; otherwise its entry reads `unchanged: <reason>`, the reason naming which of those four was checked. A small change (`flow-small`) that alters any of the four corrects it in the same commit.
