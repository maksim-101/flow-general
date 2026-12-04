# flow, general edition

flow is a small method for working with an AI agent on a project: code, documents, data or operations. Twelve skills take a piece of work from what it should achieve to a finished, checked and recorded result, and they size the process to the task (quick, standard or heavy). The owner decides at five points: the brief, the choice between mockups, the plan, the verdict on the evidence, and a release that cannot be undone. Everything else runs on, and every step leaves its state in the project's `.flow/` folder, so a new session can pick up where the last one stopped.

This edition is generated from the flow workshop once a week, from a release that has run for a week in the workshop's trial projects. Its version is in `VERSION`. It works with any agent that reads skill folders (`SKILL.md`) and an `AGENTS.md` file: Claude Code (also as the Code tab of the Claude Desktop app), Antigravity, OpenCode and Codex. It needs git and nothing else, and it installs into your own user folder, without administrator rights.

| Skill | What it does | Finished when |
|---|---|---|
| `flow-brief` | the outcome, the problem with its numbers, who it is for, done criteria, size and risk | the owner approved the brief |
| `flow-mockup` | answers questions of look, layout, flow or logic with boards and prototypes to compare | the owner chose on every board |
| `flow-plan` | compares routes, then lists tasks with the files they touch and an exact check each | the owner approved the plan |
| `flow-build` | runs the tasks; one commit per task, each with the check it passed | all checks pass on the pushed branch |
| `flow-review` | fresh reviewers check correctness, minimality and, on heavy work, security | every serious finding settled |
| `flow-verify` | evidence for every criterion; the owner gets only what needs human judgement | the evidence is recorded and handed over |
| `flow-fix` | findings and bugs: reproduce, fix the cause, cover it with a test | every item covered |
| `flow-ship` | reads the documents against the result, runs the full check, merges and releases | main has the change |
| `flow-small` | one small change outside the sequence, on the owner's yes to a short proposal | the change is on main |
| `flow-audit` | what the whole project can drop, from several kinds of evidence | the owner decided on the proposals |
| `flow-pause` | stops in the middle of a step so a new session can resume | the state is written and committed |
| `flow-next` | reads `.flow/`, says where the work stands and starts the next step | the next step runs, or waits on the owner |

## Install

Give your agent this sentence: "Install flow from `INSTALL.md` in this folder." `INSTALL.md` tells the agent which folders to copy where for your agent and your computer. You can follow it by hand too.

## Your computer's host file

`skills/flow-references/host.md` says what each tool role in the skills means on your computer. The installed one assumes nothing but git and the agent. Ready host files for two settings sit in `hosts/`: `mac-desktop-apps.md` (a Mac with the Claude Desktop app and Antigravity, for someone who is not a developer) and `windows-opencode.md` (a managed Windows laptop with OpenCode). `INSTALL.md` says how to use one.

## Opting a project in

Add this to the project's `AGENTS.md` (create the file if the project has none):

```
## Method
This project uses the flow method: start and resume with `flow-next`; state lives in `.flow/`.
Sequence: brief (mockup for visual or logic questions) -> plan -> build -> review -> verify -> ship; owner findings -> fix -> verify.
Merge: direct
```

Write `Merge: pull request` instead when finished work reaches main through a pull request. A repository without a remote copy keeps `Merge: direct`.

`AGENTS.md` holds the project's instructions for every agent. Claude Code reads it when the project has no `CLAUDE.md`; if the project needs a `CLAUDE.md` for another reason, that file contains only the line `@AGENTS.md`, so both agents read the same text.

Then start a session in the project and ask for `flow-next`. In a project that already has work, history or a list of plans, `flow-next` offers the adoption steps first (`skills/flow-references/adopt.md`).

## Working with it

Start a fresh session after every finished step. The step ends with a line naming the next one; open a new chat in the project and ask for `flow-next`. Nothing gets lost, because the records in `.flow/` carry everything the next step needs, and each step starts without the clutter of the last.

## Licence and credits

flow is under the Apache License 2.0 (`LICENSE`). Parts that follow other people's work, and their licence notices: `CREDITS.md`.
