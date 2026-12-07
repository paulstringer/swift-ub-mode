# swift-ub-mode

Swift counterparts of the [ub-mode](https://github.com/unclebob/ub-mode) discipline tools, for the experiments in `swift-agentic-quality-engineering` (see ADR 0001 in `swift-agentic-engineering`). Layout mirrors `ub-mode-home`.

| Folder | Mirrors | What goes here |
|---|---|---|
| `ub-mode/` | `ub-mode` (the skill) | Only if a Swift-adapted skill is wanted. Arm B uses the upstream skill, pinned by commit hash. An adapted copy is a different treatment and must be named as such. |
| `crapper/` | `crapper` | Complexity, coverage and CRAP |
| `dryer/` | `dryer` | Duplication |
| `mutator/` | `mutator` | Mutation testing |

## Rules

- Built by the experimental agent against briefs, never by hand (workspace `CLAUDE.md`). This repo is created empty on purpose.
- Apple first-party dependencies only: the Swift toolchain, `apple/swift-syntax`, `apple/swift-argument-parser` and other `apple/*` packages. See `swift-agentic-engineering/research/experiments/metrics-spec.md`.
- One pinned build scores every arm after the run. The pin is a commit hash in this repo.
- Code arrives only by **promotion**: built by the agent on an experiment branch, approved by the user, copied in verbatim with no operator edits, one commit per promotion naming the source branch and commit.

`uml-viewer` and `uml-auto` are not mirrored: ADR 0001 defers them.
