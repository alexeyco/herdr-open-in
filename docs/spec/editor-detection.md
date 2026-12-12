# Editor detection

## Purpose

Decides which catalog rows are installed on the current machine and therefore
which rows the picker can offer. It is a pure filter over the catalog: the
result preserves catalog order and is exactly what the picker renders.

## Global Constraints

- CLI probe: `<name> --version` with both output streams discarded; exit status
  0 means installed. Probe names are the primary command, then each alias in
  order.
- macOS app bundle: `<stem>.app` under `/Applications` or `$HOME/Applications`,
  with the row's bundle-inner CLI path present when the row records one.
- Detection never sorts: installed rows are returned in catalog order.
- Zero detected editors is exactly one error before any dialog, printed under
  the `open-in: ` prefix, with exit status 1.

## Requirements

### Installed via CLI probe

An editor SHALL count as installed when any of its probe names — the primary
command first, then each alias in order — is found on PATH, tested by running
`<name> --version` with both output streams discarded and treating exit status 0
as installed.

#### Primary command answers

- **WHEN** `code --version` exits 0 on the machine
- **THEN** the `code` row is among the detected editors and its output is not
  shown to the user

#### Alias rescues a row

- **WHEN** no `zed` command exists but `zeditor --version` exits 0
- **THEN** the `zed` row is still detected through its alias

#### Non-zero exit is not installed

- **WHEN** every probe name for a row either is missing from PATH or exits
  non-zero, and no bundle check passes for the row
- **THEN** the row is not detected: a missing command fails the probe, and only
  success counts

### Installed via macOS app bundle

On macOS a row with a bundle stem SHALL additionally count as installed when
`<stem>.app` is a directory under `/Applications` or `$HOME/Applications` and,
if the row records a bundle-inner CLI path, that path exists inside the bundle —
the check passes when the path exists or is executable, so existence alone
satisfies it and no executable mode bit is required — so a bundle whose recorded
inner CLI file is missing is not mistaken for a working install.

#### Complete bundle counts without any CLI on PATH

- **WHEN** no probe name for `android-studio` is on PATH but
  `/Applications/Android Studio.app/Contents/MacOS/studio` exists and is
  executable
- **THEN** the `android-studio` row is detected

#### Empty leftover bundle does not count

- **WHEN** `<stem>.app` exists as a directory but the row's recorded inner CLI
  path is missing inside it
- **THEN** the bundle check fails for that row

#### Bundle check is false off macOS

- **WHEN** detection runs on a non-macOS platform
- **THEN** the bundle check always answers false and the CLI probe is the only
  source of installation

### Catalog order preserved

Detection SHALL return the installed rows in catalog order by filtering, never
sorting or reordering, so the picker's menu order follows the catalog.

#### Multiple hits keep catalog relative order

- **WHEN** both a row earlier in the catalog and a row later in the catalog are
  installed
- **THEN** the detected list names them in the same relative order as the
  catalog

### Probe names shared with launch

The probe-name list used by detection (primary command then aliases) SHALL be
the same one the GUI launch consults, so a row detected as installed through a
given name is launchable through that name.

#### One list, two consumers

- **WHEN** detection or the GUI launch needs the names identifying a row
- **THEN** both use one shared list — the primary command followed by the
  aliases — rather than maintaining separate lists

### Detected list drives the picker

The detected list SHALL be handed to the picker as its display list, one row per
detected editor, in catalog order; whether and when the dialog opens is owned by
the editor-picker capability.

#### List handed over unchanged

- **WHEN** detection returns N rows in catalog order in the picker flow
- **THEN** `run_picker` passes exactly those N rows, in the same order, as the
  picker's display list

### Zero detected editors fails before the dialog

When no catalog row is installed, the picker flow SHALL return exactly one error
before opening any dialog; the error names every catalog editor's display name
and tells the user where an editor would be found (its CLI on PATH or, on macOS,
its app bundle in `/Applications` or `~/Applications`); the process exits with
status 1 printing that error under the `open-in: ` prefix.

#### Empty machine

- **WHEN** detection returns an empty list in the picker flow
- **THEN** the picker flow returns an error naming every catalog display name
  and the install-location hint, of the form
  `no supported editor was found; install one of: …`, immediately; no dialog
  opens, and the error is printed to stderr prefixed with `open-in: ` and the
  process exits 1
