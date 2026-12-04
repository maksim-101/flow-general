# This host's tools

flow's skills name tools by role. This file is the only place that says what each role means on this computer, with this agent. Read it once per session, before the first helper or role lookup.

This is the general host file: it assumes no tool beyond git and the agent itself. A setting with more tools (a host file from `hosts/`, or one the owner writes) replaces this file and nothing else.

## The setting

| Fact | Here |
|---|---|
| Agent | any agent that reads `SKILL.md` folders and `AGENTS.md` |
| How a skill is started | ask the agent for it by name ("run flow-next") |
| A fresh session | a new chat or conversation in the same project folder |
| Helper agents | where the agent offers them; otherwise the fallback in `files.md`, Who does the work |
| Shell | whatever the agent runs commands in; every command in the skills is a git command or the project's own |
| Remote copy | optional; without one, nothing is pushed (`files.md`, Practices) |

## Roles

| Role in the skills | On this host |
|---|---|
| the host's question dialog | a numbered list of options in the chat; the owner answers with the number |
| the host's research route | the agent's own web search; every cited source is opened and checked to say what the claim needs, and a source not opened is marked unverified |
| a search agent | a helper agent where available, else the main session searches itself |
| a fresh agent, a fresh verifier | a helper agent with an empty context, given only what the step names; without helpers, a new chat given only those inputs (`files.md`, Who does the work) |
| the host's rule for choosing models | the agent's default model; where the agent lets the session choose, the strongest model for plan checks, the convergence judge and security review, and a cheaper one for settled tasks |
| a mechanical-edit agent | a helper agent where available, else the main session |
| the correctness review, the minimality review, the security review | a fresh reviewer given the matching part of `review-instructions.md` beside this file; the size names the depth there |
| the reviewers of a slice in a worktree, and of review round 2 | the same fresh reviewers, each given the worktree's path and the diff range |
| the convergence judge | after three failed attempts at one problem: a fresh agent given the goal, the repository path and the list of attempts (each command and its result), asked whether the attempts converge; it answers RETRY-WITH (one changed approach), REPLAN (back to plan) or ASK (a question for the owner) |
| the host's convergence gate | none: the rule is three failed attempts |
| an outside-model consultation | a fresh agent, or a chat with another assistant the owner uses, given only the draft |
| the isolated test environment, the UI pre-run | none: checks that need one run once on the owner's computer, announced first (`verify-cases.md`, Test environments and substitutes), and what cannot run there becomes an item for the owner |
| the headless render check | none by default: open the page in a browser the agent can control where it has one and say so; otherwise the owner looks, with a plain description of what to look for |
| the web-app test tool | the project's own test tooling; without one, an owner item |
| the host's screen-design generator | none |
| the tracker | none unless the project's `AGENTS.md` names one |
| the secrets store | the system's own credential store (macOS Keychain, Windows Credential Manager) or the password manager the owner uses; the owner enters keys, the agent never reads them into the chat |
| the host's resource gate, the session scorecard, the host's idle cleanup | none |
| the host's commit scanner, the host's redaction hook, the host's hooks, a host guard, the host's branch hooks | none: the rules in `files.md` (Commits, Practices) carry these checks, and the session runs them itself |
| the host's own worktree isolation for helper agents | none assumed: a helper that works in a worktree gets one made by hand from the slice branch (`parallel-tasks.md`) |
| how this host runs a repository's git hooks | git's own: a hook in `.git/hooks/` runs when it exists; flow installs none |

## Paths and links

A `file://` link names the absolute path: `file:///Users/<name>/…` on macOS, `file:///C:/Users/<name>/…` on Windows, with spaces as `%20`. Such links go to the owner in the chat and never into a tracked file.

On Windows, a deep worktree path can pass 260 characters; `git config core.longpaths true` in the repository allows longer ones without administrator rights.

## Load on the computer

Before a long or heavy run, check what else uses the processor and memory with the system's own monitor (Activity Monitor on macOS, Task Manager on Windows, `top` on Linux), and whether the computer is on mains power.
