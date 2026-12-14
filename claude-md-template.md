<!--
CLAUDE.md SEED TEMPLATE — a portable starting point for any new project.

  UNIVERSAL   — copy verbatim on day one; true for any codebase.
  «BRACKETED» — fill in AFTER initial implementation, from the real code.

Everything above the divider is generic.
The trailing section is OPTIONAL, for domain- or workspace-specific rules —
delete it for a standalone, plain project.

Keep the file short: it holds invariants + discipline.
Uses semantic line breaks — one clause per line; write the project's docs so too.
Remove this comment after filling in the content.
-->

# «Project» — «one-line what-it-is»

«2–3 sentences: what it does and the stack.»

## Commands

```sh
«run»            # dev/run
«lint»           # lint gate — must be clean before every commit
«test»           # full suite
«test-one»       # single test file
```

## Commit & release rules   ← UNIVERSAL

- **Commit incrementally and atomically** —
  one cohesive change per commit, never bundle unrelated changes or defer commits into one late batch.
- **Every commit green**: lint + tests clean before each commit, not just at session end.
- **Commit on the fast gate, build behind it**: once lint and the fast tests are green, commit and go on with the next step
  while the slow builds run in the background; a red build's fix is amended into its commit, or folded in as a fixup once later commits sit on top —
  work left uncommitted through a long build is work other agents must dodge or may clobber.
- **A feature chain lands as a merge**: rebase its branch onto the target, then `git merge --no-ff`
  with a Conventional Commit subject that sums the feature; single fixes stay linear,
  so `git log --first-parent` reads as the feature list.
- **Conventional Commits** (`feat:`, `enhance:`, `fix:`, `refactor:`, `test:`, `docs:`, `build:`, `chore:`):
  `feat` adds what users didn't have, `enhance` improves what they already have
  (a refinement of something not yet released stays `feat`), `fix` mends what was broken;
  those three only for what the product's users see — product code not yet shown to them is still `feat`/`fix`, never `chore`;
  `build:` is what can change the app that ships — project, dependencies, CI, release scripts;
  `chore:` what can't — release commits, repo housekeeping, tool settings.
- Keep `README.md` / `docs/` in step with changed rules or setup in the same series.
- **`CHANGELOG.md` is curated, not per-commit**:
  user-observable deltas only, under `## Unreleased` as the work lands, reviewed at the cut.
- **Version bumps**: propose after a major change or once small ones pile up; never bump silently mid-feature.

## Code standards   ← UNIVERSAL

- Max ~300 lines per file; split at natural boundaries. Modularity over bloat.
- Comments only for non-obvious constraints;
  side-effectful effects get a one-line `// why:` (trigger + observable result).
- **Semantic linebreaks** in Markdown/docs: one clause per line.
- Tests: behavior over implementation detail;
  extract pure logic so it's testable without the framework.

## Working with subagents & tools   ← UNIVERSAL

- Offload research and large implementations to subagents rather than crowding one session:
  a **Sonnet** subagent for scoped research or mechanical work,
  an **Opus** subagent for design-heavy or cross-cutting implementation.
  Hand each the full spec + the relevant `docs/` pointer.
- For "where does X live" questions, prefer a code-graph tool over growing Architecture below.
- Large mechanical refactors go through a codemod
  (jscodeshift / ts-morph / `gofmt -r`), not hand edits —
  write it, run it, review the diff.

## Architecture   ← «FILL AFTER INITIAL IMPLEMENTATION»

«Layers inner → outer, dependency direction stated.
One line per layer: directory, job, key file to read.
A map, not a manual.»

## Invariants   ← «FILL AS DECISIONS LAND»

«Rules a well-meaning refactor would break.
Each with a one-line why.»

## Extended docs   ← UNIVERSAL convention

- A checkable rule earns a test, a type or a gate that enforces it, and keeps its sentence for the why.
- Docs hold only what future implementers need across several places in the code;
  what has one place in the code is documented there,
  and what carries no weight for a future decision goes to `docs/archive/` or is cut.
  Each doc's scope line says what it owns, so this file names a doc only where one of its rules depends on it.
- Comments describe the current state on its own terms; history stays in commit messages,
  and a removal reaches a doc only when it is likely to be reintroduced.
- **One fact, one home**: each topic owned by exactly one doc.
- Plans go to `docs/plans/`, link into the docs they change rather than restating them, and are deleted once shipped.
- Before editing any `.md` file, read its first three lines — heading, scope, neighbors — keep them true in the same edit,
  put what the scope excludes where the neighbors point, and keep file-describing prose to those lines.
