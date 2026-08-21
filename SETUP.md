# Setup — no Docker, no admin assumed

## 1. Layout

Create the bundle folder as a SIBLING of the repo, not inside it (so it's
never accidentally caught by repo-wide tooling):

```
C:\work\
  the-repo\              <- REPO_ROOT, your actual checkout
  copilot-bundles\       <- BUNDLE_ROOT, prepare/finalize write here
```

## 2. Install the agent files

Copy this `.github\agents\*.agent.md` and `.github\copilot-instructions.md`
into `the-repo\.github\`. In IntelliJ: GitHub Copilot Chat → agents dropdown
→ they should appear as `discuss`, `prepare`, `finalize`, `committed`. If
they don't show up, open Configure Agents... → Workspace once to force a
rescan.

For each agent, open it via the "Configure Tools..." button and set tools
per the comment block at the top of that agent's `.agent.md` file — this
has to be done once per machine since tool grants live in the IDE, not
purely in the file.

## 3. Enforce the read-only boundary (Windows, no admin required)

Before a `discuss` or `prepare` session, mark the repo read-only:

```
attrib +R "C:\work\the-repo\*.*" /S /D
```

This does not require admin rights — it's a per-file attribute you own.
Copilot's edit tool will fail loudly if it tries to write here, which is the
point: a failed write is visible, a silent one isn't.

When you're ready to apply a bundle, clear it, apply, then re-set it:

```
attrib -R "C:\work\the-repo\*.*" /S /D
robocopy "C:\work\copilot-bundles\<work-label>\<NNN>\files" "C:\work\the-repo" /E /XO
attrib +R "C:\work\the-repo\*.*" /S /D
```

`/XO` (copy only if source is newer) plus robocopy's default no-delete
behavior mirrors "never use `--delete`" from the original OpenCode setup —
deletions are recorded in the bundle's manifest for you to review and
perform by hand.

## 4. Clipboard note

Given the VDI restrictions on Ctrl+C/V, keep bundle manifests and commit
guidance short enough to select-and-right-click-copy in one go — the
`finalize` and `committed` agents are written to produce single, minimal
copy-paste blocks (a `git add` line, a commit message, a cleanup command)
rather than long transcripts, for exactly this reason.

## 5. If IT approves a local MCP server later

The above gets you the phase-separation and the immutable-bundle discipline
without any new process running. If the client later allows a small local
Node process, you can replace the read-only-attribute boundary with a real
narrow tool (a JetBrains/VS Code MCP server exposing exactly `bundle_write`
and `git_inspect`, argument-validated the same way as the original
`bundle.js` / `git_inspect.js`) — the four `.agent.md` files barely change,
you'd just point their `tools:` at the MCP server's two tools instead of the
built-in editFiles/terminal tools. Worth revisiting once VS Code is rolled
out there too, since both IDEs read the same MCP config format.
