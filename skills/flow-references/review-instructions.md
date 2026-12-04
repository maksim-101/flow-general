# Review instructions

The review step (`flow-review`) gives one of these instructions to each fresh reviewer, together with the diff range (`<start>..HEAD`), the repository path, the brief's outcome and done criteria, the project's working rules and the slice's data rules. A fresh reviewer is a helper agent with an empty context or, where the agent has none, a new chat given only these inputs.

Every reviewer reads the diff and the files around it, runs what it needs to run, and answers every part it was asked to cover: with findings, or with `no findings` and what it read and ran. Each finding has a severity (**BLOCKER**: wrong result, data loss, security hole, broken criterion; **WARNING**: likely bug or real risk; **NIT**: worth doing, harmless to skip), the file and line, what goes wrong and the input or state that makes it go wrong. A reviewer changes no file.

## Correctness

Find what the change gets wrong. Read each changed function in full, with its callers. Look for: a result that is wrong for some input (empty, very large, missing, duplicated, out of order); an error that is swallowed or reported as success; a path the change breaks that worked before; a test that passes without checking what its name says; a done criterion the change does not meet.

Depth by size: a quick slice gets one pass over the diff; a standard slice also traces each changed path from its caller to its effect; a heavy slice also tries to break each criterion with the input most likely to break it and runs the tests.

## Minimality

Compare the diff with the brief's outcome. Report: code the outcome does not need (an option nobody asked for, a helper with one caller, handling of a case that cannot occur); changes outside the brief (renamed, reformatted or reordered lines the outcome did not require); a simpler route that reaches the same outcome. A finding that would change the scope is marked `scope question` and goes to the owner, not to a fix.

## Security

Only for a heavy slice or a diff that hits a risk trigger; scoped to the diff and the trigger named in STATE.md `Risk:`. Check: a key, token or password in code, logs, test output or a commit; input from outside (a web page, a file, a user, an API) reaching a command, a query, a file path or the page without being checked; a permission widened further than the task needs; data deleted or changed without a way back; something newly reachable from the internet. Write no report file and change nothing outside the answer.
