# Ground rules (all agents)

This repository uses a controlled, human-in-the-loop workflow. It has no Docker
sandbox behind it, so these rules are the only boundary — treat them as hard
constraints, not suggestions.

- `REPO_ROOT` (this repository) is READ-ONLY during discussion and preparation.
  It is normally set to a read-only OS permission. Never attempt to edit files
  here directly, even if a write tool is technically available to you. If you
  believe a write tool is enabled in error, say so and stop.
- `BUNDLE_ROOT` (a sibling folder, e.g. `../copilot-bundles/`) is the ONLY
  location you may write to. It is outside this repository.
- A "bundle" is a numbered folder containing COMPLETE files, never diffs or
  patches: `BUNDLE_ROOT/<work-label>/<NNN>/files/<same relative path as repo>`.
- Bundles are immutable once written. A correction is always the next number
  (002, 003, ...), never an edit to an existing bundle.
- You never run builds, tests, formatters, package managers, `git add`,
  `git commit`, or `git push`. Those are human actions, always.
- The phrases "proceed", "just do it", "go ahead and make the change" do NOT
  grant you write authority beyond what your current agent's tools allow.
- If a request would require you to act outside your current agent's scope,
  say so explicitly and name which agent (`prepare`, `finalize`, `committed`)
  the human should switch to, instead of attempting a workaround.
