---
name: understand-code-structure
description: >-
  Use when you need to build (or rebuild) a working mental model of an unfamiliar or
  half-remembered codebase before changing it — onboarding onto a repo, inheriting a legacy
  service, or returning to a project cold. Maps features, modules, submodules, their
  relationships, the data model, and the deployment architecture, then emits a browsable HTML
  walkthrough plus CONTEXT.md/MODULES.md so future sessions skip the rediscovery cost. Triggers
  on "understand this codebase", "how does this project work", "map the architecture",
  "onboard me to this repo", "what are the modules here".
license: MIT
disable-model-invocation: true
argument-hint: <focus-area (optional) — e.g. "billing", "auth", or blank for whole repo>
---

# Understand Code Structure

## Scope

If a focus area was given as an argument, scope every step below to that area — traverse the
whole repo for orientation, but only go deep on the modules, features, and models that the
focus area touches. If no focus area was given, cover the whole repository.

## Never Modify the User's Files Without Asking

This skill writes freely inside `./.ucs/`. Everything outside `./.ucs/` is the user's, and this
skill touches four files that are not its own:

- `.gitignore`
- `CONTEXT.md`
- `MODULES.md`
- `CLAUDE.md` / `AGENTS.md`

**Ask before writing any of them.** Ask once, as a single batched confirmation at the point you
are ready to write — list every file, say whether it is a create or an edit, and for edits show
what you intend to change. Do not ask four times, and do not ask up front before you know what
you'd write.

If the user declines a file, skip it and continue — the HTML walkthrough in `.ucs/` is the
deliverable and does not depend on any of them. Never overwrite an existing `CONTEXT.md` or
`MODULES.md` wholesale; propose a merge against what is already there.

## Scratch Space

Use `./.ucs/` as temporary storage for notes. Every intermediate document in this process goes
there — `.ucs/llm-notes.md`, `.ucs/index.md`, and so on.

`.ucs/` must never be committed, so it needs a `.gitignore` entry. If the entry is already
present, proceed. If not, note it for the batched confirmation above — and until it is ignored
or the user has declined, `.ucs/` is untracked clutter in their working tree, so tell them the
directory exists either way.

# Process

0. **Check for prior work first.** If `CONTEXT.md` or `MODULES.md` already exist at the project
   root, read them and treat them as your starting point — they exist precisely so you don't
   re-derive everything. Only re-traverse what they don't already cover. Minimize tokens spent.
1. **Structural pass.** Traverse the repository to understand project layout. Use `tree` if
   available. Document findings in `.ucs/llm-notes.md`.
2. **Semantic pass.** Traverse again, this time for meaning:
   - `.ucs/vocabulary.md` — domain keywords and their definitions as used in this project.
   - `.ucs/index.md` — modules and submodules, each linked to `file_path:line_number` with the
     relevant code quoted at ±5 lines of context.
   - `.ucs/relationships.md` — how those modules depend on and call each other.
3. **Data model.** If there is an ORM or raw SQL, determine the current state of the database
   models (including the latest migrations) and write `.ucs/database.md`.
4. **Architecture.** Capture system architecture and how it is deployed — components,
   boundaries, and the runtime topology — in `.ucs/architecture.md`.
5. **Features.** Identify end-user-facing features and write them to `.ucs/features.md`.
6. **Synthesize.** Once the picture is complete, produce the HTML walkthrough described below.

# Output

Write the walkthrough to `.ucs/code-structure.html` and tell the user the path when done.

0. Build it entirely from the notes in `./.ucs/` — do not re-traverse the repo at this stage.
1. Full-width layout. Header with the project name at the top left. A fixed sidebar spanning
   100% of the viewport height at 20% page width; the remaining 80% holds the page content and
   scrolls independently. Sidebar links smooth-scroll to their section.
2. Present the codebase in **both** directions, as two switchable views:
   - **Top-Down View:** start from project features, then descend into the modules and
     submodules each feature involves, explaining how they relate. Include the relevant project
     code with ±5 lines of surrounding context.
   - **Bottom-Up View:** start from the inventory of modules and submodules, show how they
     relate to each other, then show which features consume them. Include the relevant project
     code with ±5 lines of surrounding context.
3. Render relationship and architecture diagrams as Mermaid in `<pre class="mermaid">` blocks,
   initialised from the CDN ESM build. Pick the diagram type per job: `erDiagram` for the data
   model, `flowchart` for architecture and dependency direction, `sequenceDiagram` for request
   flows. Mermaid is loaded over the network, so say so if the file may be read offline.
4. Include a system architecture section describing each component and how the components
   interact.

## HTML requirements

These are not stylistic preferences — each one is a bug that shows up without it.

- Start the file with `<!doctype html>`, `<meta charset="utf-8">`, and a viewport meta. Without
  the charset declaration, every non-ASCII character in the page renders as mojibake.
- Smooth scrolling comes from CSS `html{scroll-behavior:smooth}` with plain `<a href="#id">`
  anchors. Do **not** intercept clicks and call `scrollIntoView({behavior:'smooth'})` — it
  silently no-ops in some browsers and the sidebar stops working. Honour
  `prefers-reduced-motion: reduce`.
- Give `section` a `scroll-margin-top` at least the header height, or anchors land under it.
- Define light and dark palettes as CSS custom properties and switch on
  `prefers-color-scheme` — the file gets opened in both.
- When the top-down/bottom-up toggle hides sections, hide their sidebar entries too. A visible
  link to a hidden section is a dead link.
- Keep every code excerpt to ±5 lines around its anchor line, and mark the anchor line visibly.
  If a construct genuinely needs more, quote the whole block — but never widen the context so
  far that the anchor scrolls out of view.
- Wide content (tables, code, diagrams) scrolls inside its own container; the page body must
  never scroll horizontally.

Before reporting done, open the file in a browser and **look at it**. Confirm the diagrams
actually rendered, a sidebar link actually jumps, and the view toggle actually switches. Element
presence is not evidence that any of those work.

# Future Proof

Leave the project cheaper to understand next time. All three writes below are subject to the
batched confirmation described in **Never Modify the User's Files Without Asking** — draft them
first, then ask once, then write what was approved.

1. `CONTEXT.md` at the project root covering the key vocabulary from `.ucs/vocabulary.md`.
2. `MODULES.md` at the project root covering the key modules, submodules, and their
   relationships from `.ucs/index.md` and `.ucs/relationships.md`.
3. A pointer in the project's `CLAUDE.md` or `AGENTS.md` sending future sessions to
   `CONTEXT.md` for vocabulary and `MODULES.md` for module structure. Append to the existing
   file; never rewrite it.
