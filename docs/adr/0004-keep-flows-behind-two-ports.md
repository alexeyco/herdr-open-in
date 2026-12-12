# Keep flows behind two ports

## Context

Both flows need things only the surroundings can provide: the context, the
installed editors, a dialog, a state file, and a process to start. Tests need to
exercise every branch without a terminal, a real editor, or herdr.

## Decision

The open-in flow takes an `OpenInHost` trait with `workspace`, `editors`,
`last_choice`, `pick`, `save_choice`, `launch`, and `warn`; the editor flow
takes an `EditorRunner` trait with one `run` method. `src/adapters/open_in.rs`
and `src/adapters/editor_process.rs` implement them over the other adapters.
Both traits are `#[cfg_attr(test, mockall::automock)]`, and the feature tests
run against `mockall` mocks with ordered expectations. Errors cross the boundary
as `anyhow::Result`; adapters keep `Result<_, String>` and `main` prints the
chain as one `open-in: ` line.

## Status

Accepted. Reconstructed on 2026-12-12 from `src/features/open_in.rs`,
`src/features/editor.rs`, `src/adapters/open_in.rs`, and `Cargo.toml`.

## Consequences

- Every branch of both flows — zero, one, or many editors, cancel, picker
  failure, failed save, unknown editor id — is a unit test with no I/O.
- Decisions stay in features and system calls in adapters, which is the rule
  AGENTS.md states.
- Two error types meet at the adapter boundary: strings inside adapters,
  `anyhow` outside; each adapter converts once.
