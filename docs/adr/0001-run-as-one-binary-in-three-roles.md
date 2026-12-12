# Run as one binary in three roles

## Context

herdr starts a plugin in three shapes: an action, which runs and exits; a pane
entrypoint, which owns a terminal for as long as it runs; and, for this plugin,
a second entrypoint that runs an editor. The manifest could declare a different
command for each.

## Decision

One executable plays all three roles. `main` reads `HERDR_PLUGIN_ENTRYPOINT_ID`
first; `picker` and `editor` select their pane roles and any other value is an
error. Only when no entrypoint is set does `HERDR_PLUGIN_ACTION_ID` select the
action role, which asks herdr for the picker popup and exits. With neither
variable set the binary refuses to run. Every `command` entry in
`herdr-plugin.toml` is the same `./target/release/herdr-open-in`.

## Status

Accepted. Reconstructed on 2026-12-12 from `src/main.rs` and
`herdr-plugin.toml`.

## Consequences

- One build artifact, one manifest `[[build]]` command, and one error line
  format serve every role.
- The action process never draws anything; it exits as soon as the popup is
  ordered, so its exit status says nothing about the launch.
- The editor pane is a second copy of the binary that receives the chosen editor
  id and directory through `OPEN_IN_EDITOR` and `OPEN_IN_DIR`; the values are
  looked up again in the catalog, never trusted as a command.
- A user who runs the binary by hand gets a named error instead of a dialog.
