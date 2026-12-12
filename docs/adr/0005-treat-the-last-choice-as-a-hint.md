# Treat the last choice as a hint

## Context

A user with several editors usually picks the same one. Remembering it saves a
keystroke, but a saved choice can be stale, unreadable, or point at an editor
that has been uninstalled.

## Decision

The id of the last chosen editor is stored in
`HERDR_PLUGIN_STATE_DIR/last-editor` and used only to preselect a row in the
dialog. It is written only when there was a real choice — never after the
single-editor launch — through a sibling temporary file and a rename, and a
failed write is a warning line, not an error. A blank, unreadable, or unknown
stored id selects the first row. The saved id never decides what is launched:
the user still confirms the dialog.

## Status

Accepted. Reconstructed on 2026-12-12 from `src/adapters/state.rs`,
`src/adapters/picker.rs`, `src/features/open_in.rs`, and the last choice state
specification.

## Consequences

- A broken state directory costs one warning line; the launch still happens.
- An uninstalled editor cannot be launched by accident from a stale file.
- With one installed editor the dialog and the state file are skipped; with
  several, a machine without a state directory loses only the preselection.
