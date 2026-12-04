# Installing flow

These are instructions for the agent that installs flow, or for a person doing it by hand. Everything goes into the user's own folders; no step needs administrator rights. The only prerequisite is git. Where git is missing, the owner installs it: on Windows with Git for Windows, on macOS with Apple's command line tools (`xcode-select --install`). Whether either works without administrator rights on a managed computer is not yet checked; on a work laptop, ask the IT department first.

## 1. Where the skills go

Copy every folder under `skills/` of this edition (the twelve `flow-…` folders and `flow-references`) into the skills folder of each agent the user works with. `~` is the user's home folder (`C:\Users\<name>` on Windows).

| Agent | Skills folder |
|---|---|
| Claude Code, and the Code tab of the Claude Desktop app | `~/.claude/skills/` |
| Antigravity app and IDE | `~/.gemini/config/skills/` |
| Antigravity CLI | `~/.gemini/skills/` |
| OpenCode | `~/.config/opencode/skills/` |
| Codex | `~/.agents/skills/` |

Create a folder that does not exist yet. A folder of the same name from an earlier flow edition is replaced whole, so no file of the old edition stays behind; folders of other skills are left alone.

The skills of the Claude Desktop app's chat (uploaded one by one as zip files) cannot hold flow, because the skills read each other's files: flow runs in the Code tab.

## 2. One permission for Claude Code

Claude Code asks before it reads a file outside the project, and flow's skills read their shared files in `flow-references`. Add this rule to the user's settings file `~/.claude/settings.json` (create the file with `{}` if it does not exist), merging it into an existing `permissions.allow` list:

```
{ "permissions": { "allow": ["Read(~/.claude/skills/**)"] } }
```

The other agents are expected to read those files without a further setting: OpenCode's documentation says it reads outside the project without asking, and the Antigravity CLI read them in a test on a Mac where the home folder was a trusted workspace. Codex and the Antigravity app are untested. If an agent asks before reading a file in `flow-references`, allow it for that folder.

## 3. The host file

`flow-references/host.md` describes the user's computer and agent. The general one fits any setting. When one of the files in `hosts/` matches the user's setting, copy it over `flow-references/host.md` in each skills folder of step 1. Each later update repeats this step, since the update replaces `flow-references` whole.

## 4. Check

Start a new session in any folder and ask the agent which flow skills it knows: it should list the twelve `flow-…` skills. Then ask it to read `flow-references/files.md` through the `flow-next` skill: the read should work without an error.

## Updating

A new edition comes once a week. Get it (`git pull` in this folder, or the new copy the owner sends), then repeat steps 1 and 3. `VERSION` in this folder names the newest edition, and `flow-references/VERSION` in a skills folder the installed one; when they differ, the update is due.
