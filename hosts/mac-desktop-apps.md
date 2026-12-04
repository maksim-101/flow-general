# This host's tools: a Mac with the Claude Desktop app and Antigravity

flow's skills name tools by role. This file is the only place that says what each role means on this computer, with this agent. Read it once per session, before the first helper or role lookup.

This host file is for one person who is not a developer, working on their own Mac with the Claude Desktop app (its Code tab) and the Antigravity app, with git and no other developer tools. It replaces the general host file in each skills folder (`INSTALL.md`, step 3).

## The setting

| Fact | Here |
|---|---|
| Agent | Claude Code in the Code tab of the Claude Desktop app, or the Antigravity app; both read `AGENTS.md` and the installed skills |
| How a skill is started | ask for it by name ("run flow-next"); in the Code tab, typing `/flow-next` works too |
| A fresh session | a new session in the Code tab, or a new conversation in Antigravity, in the same project folder |
| Helper agents | both apps start helpers with an empty context; Claude Code's run on the model the session chooses, Antigravity's on a tier (`flash` or `pro`) |
| Shell | zsh on macOS; git from Apple's command line tools |
| Remote copy | none to begin with: nothing is pushed until the owner sets one up |

## Roles

| Role in the skills | On this host |
|---|---|
| the host's question dialog | the app's own question dialog where it shows one; otherwise a numbered list in the chat |
| the host's research route | the agent's own web search; every cited source is opened and checked to say what the claim needs, and a source not opened is marked unverified |
| a search agent | a helper agent where available, else the main session searches itself |
| a fresh agent, a fresh verifier | a helper agent with an empty context, given only what the step names; without helpers, a new chat given only those inputs (`files.md`, Who does the work) |
| the host's rule for choosing models | Claude Code: the strongest model for plan checks, the convergence judge and security review, a cheaper one for settled tasks; Antigravity: `pro` for those, `flash` for settled tasks |
| a mechanical-edit agent | a helper agent where available, else the main session |
| the correctness review, the minimality review, the security review | a fresh reviewer given the matching part of `review-instructions.md` beside this file; the size names the depth there |
| the reviewers of a slice in a worktree, and of review round 2 | the same fresh reviewers, each given the worktree's path and the diff range |
| the convergence judge | after three failed attempts at one problem: a fresh agent given the goal, the repository path and the list of attempts (each command and its result), asked whether the attempts converge; it answers RETRY-WITH (one changed approach), REPLAN (back to plan) or ASK (a question for the owner) |
| the host's convergence gate | none: the rule is three failed attempts |
| an outside-model consultation | a fresh agent, or a chat with another assistant the owner uses, given only the draft |
| the isolated test environment, the UI pre-run | none: checks that need one run once on the owner's computer, announced first (`verify-cases.md`, Test environments and substitutes), and what cannot run there becomes an item for the owner |
| the headless render check | the Browser pane of the Code tab, or Antigravity's built-in browser; both use a clean profile without the owner's logins; say which was used |
| the web-app test tool | the project's own test tooling; without one, an owner item |
| the host's screen-design generator | none |
| the tracker | none unless the project's `AGENTS.md` names one |
| the secrets store | the macOS Keychain (the Keychain Access app); the owner enters keys there, and a program reads them at run time |
| the host's resource gate, the session scorecard, the host's idle cleanup | none |
| the host's commit scanner, the host's redaction hook, the host's hooks, a host guard, the host's branch hooks | none: the rules in `files.md` (Commits, Practices) carry these checks, and the session runs them itself |
| the host's own worktree isolation for helper agents | none assumed: a helper that works in a worktree gets one made by hand from the slice branch (`parallel-tasks.md`) |
| how this host runs a repository's git hooks | git's own: a hook in `.git/hooks/` runs when it exists; flow installs none |

## Paths and links

A `file://` link names the absolute path: `file:///Users/<name>/…` on macOS, `file:///C:/Users/<name>/…` on Windows, with spaces as `%20`. Such links go to the owner in the chat and never into a tracked file.

On Windows, a deep worktree path can pass 260 characters; `git config core.longpaths true` in the repository allows longer ones without administrator rights.

## Load on the computer

Before a long or heavy run, check what else uses the processor and memory with the system's own monitor (Activity Monitor on macOS, Task Manager on Windows, `top` on Linux), and whether the computer is on mains power.

## Writing for this owner

The owner is not a developer. Every question names in plain words what each answer changes, and every item handed over for judgement says what to look at and where, in one or two sentences, without technical terms. Answer in the language the owner writes in.
