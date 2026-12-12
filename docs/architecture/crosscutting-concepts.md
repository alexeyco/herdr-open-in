# 8. Crosscutting Concepts

## Error Convention

Every failure is one stderr line prefixed with `open-in: ` and an exit status of
1; cancellation prints nothing and exits 0. `main` renders the `anyhow` error
chain, adapters hand it `String` messages, and nothing is written to stdout,
because the popup's stdout is the terminal the dialog draws on (`src/main.rs`,
`src/adapters/open_in.rs`). The line names what is missing and what to do, for
example `HERDR_BIN_PATH is not set or blank; invoke this action from herdr`.

## Environment Variables

The plugin reads only what herdr sets plus the two values it passes to itself.
`OPEN_IN_EDITOR` and `OPEN_IN_DIR` carry the chosen editor id and the directory
to the editor tab through `--env`; everything prefixed `HERDR_` comes from herdr
(`src/adapters/environment.rs`, `src/adapters/tab.rs`).

## Directory Resolution

The directory to open is the first non-blank value among the context's
`worktree.checkout_path`, `workspace_cwd`, and `focused_pane_cwd`; without any
of them the flow fails with
`no directory in plugin context; invoke this action inside a workspace`. The
`workspace_id` used to open a tab is read separately from the context and fails
the same way when blank (`src/adapters/context.rs`).

## Catalog Order and Argv Assembly

Detection returns the installed rows in catalog order, which is the order the
dialog shows and the order the fallback to the first row relies on. Each row
carries its arguments; the directory replaces the row's placeholder when the
argv is built, so the directory is always an argument and never a working
directory the GUI process inherits (`src/features/editor.rs`,
`src/adapters/launch.rs`).

## Detached Children

A GUI editor is spawned with `Command::process_group(0)` and null stdio. The
popup command leads the popup terminal's foreground process group, so when the
popup closes the kernel sends `SIGHUP` to that group; the editor's own group
never receives it (`src/adapters/launch.rs`).

## Atomic State Write

The `last-editor` file is written to a sibling temporary file named with the
process id and renamed over the target; a failed rename removes the temporary
file. The plugin reads it only before the dialog and never after a launch
(`src/adapters/state.rs`).

## Terminal Handling

The dialog is a ratatui list drawn in crossterm raw mode with the terminal's
default colors; the selected row is highlighted with the reversed style
modifier. Only Up, Down, Enter, and Esc act; every other key is ignored
(`src/adapters/picker.rs`).
