# Controlled Copilot Workflow (IntelliJ)

A human-controlled workflow for using GitHub Copilot in IntelliJ on an
existing client repository, adapted from a Docker-based OpenCode workflow
for an environment where Docker, admin rights, and clipboard access are all
restricted (Citrix VDI).

The design separates **understanding code** from **changing code**:

- the repository is kept read-only (OS file attribute) during discussion and
  preparation;
- a `discuss` agent can read and reason about the code but cannot write
  anywhere;
- a `prepare` agent may write only into an external, numbered bundle folder;
- bundles contain complete files, not patches;
- the human applies bundles, reviews the diff in the IDE, builds, tests,
  stages, commits, and pushes;
- a `finalize` agent gets narrow, read-only Git inspection plus optional
  documentation-bundle authority;
- a `committed` agent can report only a cleanup command scoped to that one
  piece of work.

## Why this exists

Copilot's agent mode is capable of editing files directly and running
terminal commands. That's useful, but on a client engagement it's more
authority than is comfortable to hand to a model working against a live
repository — especially with no container boundary available to fall back
on.

This setup keeps the same goal as the OpenCode version it's based on:

> Give the model broad read access for engineering reasoning while keeping
> mutation authority narrow, explicit, and reversible.

Without Docker, the boundary is enforced with an OS-level read-only
attribute on the repo plus a separate writable bundle folder, and with
per-agent tool configuration in Copilot rather than a container-level
mount. See [`SETUP.md`](./SETUP.md) for the exact mechanics, and
[`LIMITATIONS.md`](#known-limitations) below for what that trades away
compared to the original.

## Repository contents

```
.
├── README.md
├── SETUP.md
└── .github/
    ├── copilot-instructions.md
    └── agents/
        ├── discuss.agent.md
        ├── prepare.agent.md
        ├── finalize.agent.md
        └── committed.agent.md
```

## Authority model

| Agent      | Read repo | Git inspect         | Write bundle              | Edit repo directly | Intended use                                  |
|------------|-----------|----------------------|----------------------------|---------------------|------------------------------------------------|
| `discuss`  | yes       | no                   | no                          | no                  | design, review, debugging discussion           |
| `prepare`  | yes       | no                   | yes                         | no                  | create one immutable implementation bundle     |
| `finalize` | yes       | status/diff/log only | docs bundle only if needed | no                  | review tested state, produce commit guidance   |
| `committed`| yes       | status/log only      | no                          | no                  | verify commit, print scoped cleanup command    |

The repository is kept read-only at the OS level for `discuss` and
`prepare`; it's only unlocked briefly, by hand, to apply a bundle.

## Using the workflow

### Discuss

Pick the `discuss` agent for architecture, code review, debugging, and
design conversation. It cannot create or modify a bundle. Phrases like
"proceed" or "make the change" do not grant it write authority — that's
enforced by which tools are enabled for this agent, not by politeness.

### Prepare

When a change is ready to implement, switch to the `prepare` agent and give
it a short work label, e.g. `mapping-memory`. It re-reads the *current*
repository (never assumes an earlier bundle was applied) and writes exactly
one new numbered bundle of complete files to `BUNDLE_ROOT/<work-label>/<NNN>/`.

### Review, apply, build, test

Apply the bundle by hand using the command in its manifest (`robocopy` by
default — see `SETUP.md`), then review the real changes in the IDE, run the
build yourself, run the tests yourself. If something fails, go back to
`discuss` with the evidence. When ready for another attempt, run `prepare`
again with the same work label — that creates `002`, not an overwrite of
`001`.

### Finalize

Once the applied bundle has passed your tests, switch to the `finalize`
agent. It inspects Git state through a narrow, read-only path, cross-checks
it against the bundle's manifest, optionally produces a documentation
bundle, and gives explicit `git add`/`git commit` guidance naming specific
files. It never stages or commits anything itself.

### Committed

After you've committed by hand, switch to the `committed` agent. It
verifies the commit landed and prints one cleanup command scoped to that
work label's bundle folder. It never runs the cleanup itself.

## Known limitations

Compared to the Docker-based original, this setup trades a physical
container boundary for OS file permissions and IDE tool configuration:

- A read-only file attribute can be cleared by anything running as your
  user — it's a speed bump against accidental writes, not a security
  boundary against a compromised or jailbroken model.
- There's no narrow, argument-validated `bundle`/`git_inspect` tool the way
  the original had via a custom OpenCode plugin — bundle discipline here
  relies on the `prepare`/`finalize` agents' instructions plus the repo
  being locked at the OS level while they run.
- Whether `finalize`/`committed` can run `git status`/`diff`/`log`
  themselves depends on IntelliJ's Copilot build supporting a terminal
  command allow-list. If it doesn't yet, those agents fall back to asking
  you to paste the output instead.

If a local Node process is ever approved on the client machine, an MCP
server exposing narrow `bundle_write`/`git_inspect` tools (mirroring the
original `bundle.js`/`git_inspect.js`) would close most of this gap — see
the last section of `SETUP.md`.

## Non-goals

This setup intentionally does not:

- let the model edit the real source tree directly;
- let the model run builds, tests, formatters, or package managers;
- let the model stage, commit, or push;
- apply bundles automatically;
- clean up bundle history automatically;
- promise that generated code is correct.

The point is not maximum autonomy — it's useful Copilot assistance with
explicit, reviewable handoffs back to the human, adapted from
[pramalin/opencode-controlled-workflow](https://github.com/pramalin/opencode-controlled-workflow)
for a restricted client environment.
