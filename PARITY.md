# Parity Status

Sego's implementation is the Rust workspace under [`rust/`](rust/). Parity work —
making the Rust implementation behaviour-compatible with earlier prototypes — is
internal engineering history, and it is finished: the parity scaffolding that used
to sit alongside the workspace has been removed.

## What is public and what is not

| Layer | Location | Public? | Status |
|---|---|---|---|
| Rust workspace (the implementation) | [`rust/`](rust/) | yes | active |
| Archived upstream TypeScript snapshot used for parity comparison | `archive/claude_code_ts_snapshot/` | **no** | gitignored; never committed to this repository |

The archived snapshot is **not** part of this repository and never has been. It was
used as read-only forensic and design reference; see
[docs/LEGACY_SOURCE_BOUNDARY.md](docs/LEGACY_SOURCE_BOUNDARY.md) for the boundary.

## What was removed, and why

A Python parity scaffolding used to live under `src/` and `tests/`. It mirrored the
command and tool surface so the two implementations could be compared; it was never
the mainline, was not built, was not covered by CI, and was not part of the
supported user path.

Once the parity work is finished, a second non-shipping copy of the same surface is
not a record of anything — it is a second thing that can drift, and the only way to
notice the drift is to read it. The Rust workspace is the definition now.

Nothing observable changed: no shipped binary, test, workflow, or configuration
referenced it.

## Where to go instead

- [README.md](README.md) — overview and quick start
- [USAGE.md](USAGE.md) — task-oriented usage
- [ROADMAP.md](ROADMAP.md) — current direction
- [CHANGELOG.md](CHANGELOG.md) — released changes
- [DEVELOPMENT.md](DEVELOPMENT.md) — how to build and test
