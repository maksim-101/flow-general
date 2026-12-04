# PR body

Used by `ship` in collaborative repos, and for any PR or issue drafted for someone else's repository (which the owner approves before it is posted). Solo repos merge without a PR; their commits carry the `Verified:` and `Rollback:` trailers instead.

Adapted from Matt Pocock's `pr` skill (github.com/mattpocock/skills, MIT), whose Summary guidance comes from Dex Horthy's `show-me` skill (github.com/humanlayer/humanlayer). See `CREDITS.md` at the repository root.

## Template

```markdown
## Summary

<the smallest view that makes the change clear>

## Evidence

**Before:** <screenshot, output or failing check>
**After:** <screenshot, output or passing check>

## Merge danger

**Door:** one-way | two-way
**Blast radius:** <one word>, <what could be affected>
```

No preamble, short prose, the project's own vocabulary.

## Summary: pick one view, rarely two

- **Pseudocode** for logic or an algorithm.
- **Call tree** for runtime control flow (`submitForm → createSession → persistPrompt`).
- **Component tree** for UI structure, with the state and module boundaries that matter.
- **Shallow file tree** for a refactor or new files, one comment per directory.
- **Mermaid sequence diagram** for interaction between parts.
- **`diff` block of any of the above** when the shape already exists and the point is what changed (`+` the new node, `-` the removed one).
- **The full code block** only when most of it is new or the reader needs a copyable target.

Keep only the calls, files, props and states the reviewer needs; place each view next to the sentence it supports.

## Evidence

Take it from the slice: `VERIFY.md` and `evidence/`. Screenshots before and after are the strongest evidence for visible changes; for everything else, the exact check that failed before and passes now. Where a mockup was chosen, the mockup screenshot can stand as "intended".

## Merge danger

- **Door:** two-way if a revert undoes it completely; one-way if it deletes or migrates data, changes a public interface others depend on, sends something outward, or is otherwise hard to take back. Copy the `Rollback:` trailers' extra steps here.
- **Blast radius:** who or what could break: layout, consumers of an API, mobile, other projects, a deploy.
