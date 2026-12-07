# Release notes — changelog, store text, version numbers
Fragment for a project that ships versions to users: what earns a changelog entry and how it reads, the store's "What's New", and which number a release gets.
Neighbors: the seed `claude-md-template.md`.
A project copies these rules into its own `docs/release.md`, next to how it cuts a release,
and says who its users are ("student", "learner") where this file says "user".
Then rewrite this header paragraph.

### Changelog
- `CHANGELOG.md` lists what the user can newly do or see, newest first.
  An entry lands under `## Unreleased` with the work it describes;
  the release script renames that heading to `## VERSION — YYYY-MM-DD` and refuses an empty one.
- Each version opens with a `Summary:` line, and a `Zusammenfassung:` line where the app speaks German:
  the version in one sentence, in the user's words.
- An entry names something new: a feature, a screen, a mode.
  A refinement of what was there stays in its commit message — wording, layout, look, a setting, a fallback, a polish.
  A fix gets a line only where the user saw something break: a crash, lost data, a screen that would not open.
  A release where nothing clears this bar gets one short line per screen the user sees changed.
- Tooling, CI and docs never appear.
- One piece of work is one bullet, however many commits it took.
- A bullet is one plain sentence about what the user sees and hears, in their words:
  no internal terms, no explanation clause
- Right before the cut, `## Unreleased` is reviewed once: 
  prune and merge, reword for the user, then order the bullets from what most users meet to what fewest do.
- Strike every line a user would not miss; when the owner strikes one, sharpen this rule.

### The store's "What's New"
Where the release pipeline fills the store, a per-release file holds it, rewritten at each cut;
elsewhere it is handed to the owner to paste at each release.
It is a few short bullets in each language the store page has, each on its own line starting with "• ",
one per new thing the version brings;
refinements never get a bullet of their own, at most one compressed closing bullet such as "• Smaller touches to reminders and the trees.".

### Version numbers
- A major breaks with what came before for good:
  a storage format that cannot be read back, a platform version left behind, a new way the app reaches the user.
- A minor adds something the user can newly do: a feature, a screen, a mode.
- A patch refines what is there
- Every upload is its own version; a fix after an upload is the next patch.
- A version leaves out a zero patch (2.8, not 2.8.0), the same everywhere it is written.
