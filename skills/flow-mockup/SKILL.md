---
name: flow-mockup
description: Prototype step of the flow method. Turns a brief's open questions about look, layout, flow, sound or logic into rendered mockups, clickable prototypes or logic walkthroughs with real content, side by side and render-verified, so the owner decides by seeing and trying before planning. Use when a brief has [judge] criteria about how something looks, flows or sounds, when a UI is new, when a state model or rule set needs checking, or when the owner asks for a mockup or prototype.
---

# mockup

Settle the requirements the owner can only judge by seeing or trying, before any of it is planned or built. A choice made on a mockup costs minutes; the same choice made after build costs a fix loop.

Read `../flow-references/files.md` (relative to this skill's folder) once per session.

## 1. Pick the boards

For static boards, lock the direction first: who it is for, the aesthetic named precisely ("dense editorial", not "clean and modern"), one signature element, and the hard constraints (platform, size, contrast). A new surface in an app that already has the same kind of component takes those siblings as its direction: their container, type and motion, varying only what the board asks. Each board states its direction at the top.

From the brief's draft, list every decision that needs seeing or trying: one board per decision. For each, choose the fidelity:

- **Static board:** layout, colour, type, density, wording. Two to four variants side by side, each labelled with the one thing that differs.
- **Clickable prototype:** a flow, an interaction, timing, audio. One path end to end; whatever is not built yet is faked (canned responses, recorded audio), and the screen says so.
- **Choice board:** a decision between rules or behaviours the owner must pick from. One open question per board, answered on one worked example from the project's own data, each option's outcome side by side, with the rules common to all options in a box of their own. A logic prototype is too much to read through and choose from.
- **Logic prototype:** for checking, by the agent or the owner exploring, whether a state model or rule set behaves right (what happens on pause, skip, a new page, a lost connection). One HTML file holding the logic in memory: free-play buttons for every event, plus guided walkthroughs of the cases that are hard to reason about on paper, and the full state shown after every action, so the owner can drive it without reading code.

**Done when** each decision has a board and a fidelity; the list goes to the owner with the boards in step 4.

## 2. Build

One file per board: `.flow/NN-<slug>/mockups/<board>.html`, inline CSS and JS, no network calls beyond a pinned CDN library where unavoidable. Audio, video and other large media go in `mockups/<board>/assets/`, referenced by relative path. Scripts that generate those assets are committed in `mockups/<board>/scripts/`, never left in a temporary folder outside the repository, so the next round can rerun them; API keys reach them from the secrets store at run time (`../flow-references/host.md`, the secrets store), never inline.

- **Real content:** the project's actual texts, labels, data and language, never placeholder text.
- **Real options:** where the project already has them, menus, buttons, actions and statuses come from the code's own lists (an enum, a config, a route table); one the board adds that the code does not offer is labelled new on the board, so the brief does not take it in unnoticed.
- **The real frame:** show the thing where it will live (an extension popup at its real size on top of a real article page, a phone screen, a menu bar), not floating on white. Where the project already has UI code, copy its real CSS into the board instead of imitating it.
- **Coverage:** each board says what it covers and what it left out, and why ("voice A: 1 of 12 presets reads the target language; voice B tried instead"), so the owner never has to ask whether an option was missing.
- **Comparisons across rounds:** for boards judged by ear or taste, run them blind (variants labelled by letter, the mapping kept in the board's source or a sidecar file) and keep one known variant from the previous round as an anchor, so ratings stay comparable between rounds.
- **Design tokens:** if the project has a `DESIGN.md`, use its tokens.
- **Generated designs:** the host's screen-design generator, where `../flow-references/host.md` names one, is an option; the HTML board stays the record.

Mockups are throwaway: `build` reads them as reference and never imports their code.

## 3. Render-check before showing

Render every board yourself with the headless render check, at the sizes that matter for it. Fix overflow, missing fonts, clipped text and empty states, then save a screenshot per board next to its HTML. Where a criterion is about space (no scroll, no overflow, fits screen X), the render also asserts it (for an HTML board, each panel's `scrollHeight` within its `clientHeight`, the panel inside the screen's box) and exits non-zero otherwise, at the smallest size that matters; a screenshot alone does not show a few pixels of overflow. Never open a board in a visible browser to check it.

**Done when** every board renders clean at its sizes and its screenshot is saved.

## 4. Show and choose

Give the owner the `file://` links of the HTML boards (and their screenshots), say in one line what each board asks, then ask for a choice per board. Each question's own text carries the board's full `file://` URL (an absolute path, never a bare file name), since a dialog hides the prose of its turn and the boards sit in the hidden `.flow/` folder. With up to four variants, use the host's question dialog: each option names the variant and what it costs to build. With more, or on boards the owner must listen to or try first, put a rating field per variant on the board itself and let them answer in text.

While boards are out, STATE.md says `Step: mockup`, `Waiting on: the owner: choice per board`. Write each answer (ratings, choice, the next round's request) to STATE.md `## Decisions` and the board's notes the moment the owner gives it, before building anything else.

Changes the owner asks for become a new variant on the same board; a request in direction words ("turn it round", "the other way") is restated in concrete terms in the next board's notes, so the owner can correct it on sight. If a board goes three rounds without converging, ask which constraint is unclear instead of building a fourth, and ask the owner to describe the target in concrete terms (what sits where, which way it points or moves), since words such as "the other way round" read differently on each side.

## 5. Fold the decisions back

- In BRIEF.md: the chosen variant per board, its screenshot as the reference for the matching `[judge]` criterion, and any criterion the prototype changed or added.
- Standing design decisions (palette, type, tone of voice) go into the project's `AGENTS.md`, or its `DESIGN.md` if it has one.
- Commit the mockups and screenshots.

**Done when** the owner has chosen for every board, the brief carries the choices, everything is committed, and STATE.md says `Step: brief` (approval pending) with a History line.
