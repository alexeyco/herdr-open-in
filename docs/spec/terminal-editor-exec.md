# Terminal editor execution

## Purpose

Runs the pane that a terminal editor choice opens: the pane reads the chosen
editor id and the directory from the environment and runs the editor's CLI in
the foreground, waiting for it to exit.

## Global Constraints

- Required environment: `OPEN_IN_EDITOR` and `OPEN_IN_DIR`; a value that is
  unset, non-UTF-8, or blank after trimming counts as absent.
- The editor id is resolved by exact match against the entire catalog, with no
  kind filter.
- The editor runs with the row's bare primary command and argv template,
  inherited stdio, and the plugin waits for its exit status.
- Any failure prints one stderr line with the `open-in: ` prefix and exits with
  status 1; a zero child exit is a clean success with no output.

## Requirements

### Mode requires both environment variables

The `editor` entrypoint SHALL read `OPEN_IN_EDITOR` and `OPEN_IN_DIR` as
required values; a variable that is unset, non-UTF-8, or blank (whitespace-only
after trimming) is treated as absent and fails with an error naming the
variable.

#### Missing editor id

- **WHEN** the pane runs with `HERDR_PLUGIN_ENTRYPOINT_ID=editor` and
  `OPEN_IN_EDITOR` unset or blank
- **THEN** the process prints, under the `open-in: ` prefix, an error naming the
  variable, of the form `OPEN_IN_EDITOR is not set or blank`, on stderr and
  exits 1 before consulting the directory

#### Missing directory

- **WHEN** `OPEN_IN_EDITOR` is set but `OPEN_IN_DIR` is unset or blank
- **THEN** the error names `OPEN_IN_DIR` in the same form

### Editor id resolves against the full catalog

The editor id SHALL be resolved by exact match against the entire catalog with
no kind filter, and an unknown id SHALL fail with an error naming the id and
listing every known catalog id.

#### Known terminal id resolves

- **WHEN** `OPEN_IN_EDITOR` is a catalog id such as `nvim`, `vim`, or `helix`
- **THEN** the corresponding row is selected for execution

#### Unknown id lists the known ones

- **WHEN** `OPEN_IN_EDITOR` holds an id that is not in the catalog
- **THEN** the process fails with `open-in: unknown editor \`<id>\`; known
  editors: <comma-separated catalog ids>` and exits 1

#### GUI id is not filtered out

- **WHEN** a GUI row's id (for example `code`) arrives in `OPEN_IN_EDITOR`
- **THEN** the resolution still succeeds and that row's command is executed in
  the foreground — this path applies no kind filter

### Foreground execution owning the tty

The chosen editor SHALL run as the row's bare primary command with the row's
argv template and the directory substituted for the single `<dir>` placeholder,
with default (inherited) stdio so the editor owns the tab's tty, and the plugin
SHALL wait for the child's exit status before returning.

#### Terminal row argv

- **WHEN** `OPEN_IN_EDITOR=nvim` and `OPEN_IN_DIR=/home/u/demo`
- **THEN** the process runs `nvim /home/u/demo` (the bare `<dir>` template
  substituted) and blocks until nvim exits

#### Bare command only, no alias probing

- **WHEN** the editor row's primary command is not on PATH but an alias or a
  known absolute install location would resolve it
- **THEN** this path still executes the bare primary command — unlike the GUI
  launch, no alias or fallback-path probing happens here

### Failure reporting

A spawn failure SHALL produce an error naming the editor's display name and the
command with the OS error appended; a non-zero child exit SHALL produce an error
naming the display name and the exit status. Either error goes to stderr under
the `open-in: ` prefix and the process exits 1; a zero child exit is a clean
success with no output.

#### Command cannot be spawned

- **WHEN** the row's bare command cannot be executed (for example it is missing
  from PATH)
- **THEN** the process prints `open-in: failed to launch <Name> (\`<cmd>\`):
  <os error>` and exits 1

#### Editor exits non-zero

- **WHEN** the editor process runs but exits with a non-zero status
- **THEN** the process prints `open-in: <Name> exited with <status>` and exits 1

#### Editor exits zero

- **WHEN** the editor process exits successfully
- **THEN** the plugin prints nothing to stderr and exits 0
