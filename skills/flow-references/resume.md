# Resuming a slice

Read when `flow-next` resumes a slice that was paused mid-step or that lay still.

## In progress

If STATE.md has an `## In progress` section, the slice was paused mid-step: resume from its `Next:`, take `Tried:` as attempts not to repeat, check that anything under `Running:` is still in the state described, and recheck every environment or command claim in it marked `assumed` or left unmarked, and every `observed` one older than the last restart of what it describes. The section stays, with a first line `Resumed: <date>` (a later resume replaces the date), until the resumed step makes its first commit: that commit deletes the section and adds the History line `resumed`. A session that stalls before then leaves it for the next.

## A slice that lay still

When the slice resumes after the owner rejected its result, or more than a day after the slice branch's last commit, read the brief's outcome number (or the Problem's numbers) again where one command or log shows it: a slice that would no longer move it sets `Waiting on: the owner: continue / back to brief / drop`, with the reading, and commits it before the step resumes.
