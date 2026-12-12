# Launch GUI editors detached and terminal editors in a tab

## Context

The picker runs as a popup pane command, which makes it the session leader of
the popup's terminal. When the popup closes, the kernel hangs up the terminal
and sends `SIGHUP` to its foreground process group. A GUI editor spawned as a
plain child would die with the popup; a terminal editor needs a terminal the
popup cannot give it.

## Decision

A GUI row is spawned detached: its own process group through
`Command::process_group(0)`, null stdio, and no wait; the launcher is the CLI
found by probing `PATH`, aliases, and known install locations, or on macOS the
installed bundle opened with `open -n -a`. A terminal row is not spawned by the
picker at all: the picker asks herdr for a tab whose command is this binary's
`editor` entrypoint, passes the editor id and directory with `--env`, and
focuses the tab. The editor pane then runs the editor in the foreground with
inherited stdio and turns its exit status into its own.

## Status

Accepted. Reconstructed on 2026-12-12 from `src/adapters/launch.rs`,
`src/adapters/tab.rs`, `src/adapters/editor_process.rs`, and the editor launch
and terminal editor execution specifications.

## Consequences

- The picker can exit immediately after either launch; nothing it starts dies
  with the popup.
- `process_group(0)` needs no `unsafe`, which keeps the no-`unsafe` rule; std
  offers no safe `setsid`.
- The terminal-editor tab depends on herdr honoring `--env` and on the
  `plugin pane open` reply carrying the tab id.
- The detached launch is verified only on Unix: the test that checks the child's
  process group is `#[cfg(unix)]`.
