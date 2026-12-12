# Editor launch

## Purpose

Starts the editor the picker chose on the resolved workspace directory: a GUI
editor as a detached process that outlives the picker popup, a terminal editor
through a herdr tab. Every launch is fire-and-forget: the plugin spawns the
child, does not wait for it, and exits.

## Global Constraints

- Dispatch by the row's kind: `Gui` through the detached GUI path, `Terminal`
  through the herdr tab request.
- CLI discovery order: the bare command, then each alias, on `PATH`; then the
  absolute install locations: on macOS `/usr/local/bin/<name>` and
  `/Applications/<stem>.app/<bundle_cli>`, on Linux `/usr/bin`, `/usr/snap/bin`,
  and `/snap/bin`.
- A probe runs `<candidate> --version` with both streams discarded; exit status
  0 means found.
- macOS fallback: `open -n -a "<full bundle path>" <dir>`.
- The child's stdin, stdout, and stderr are the null device; on unix the child
  gets its own process group.
- Failure messages:
  ``cannot launch <Name>: no `<cmd>` CLI found on PATH or at the known install locations``
  and `failed to launch <Name> with <program>: <error>`, printed on stderr with
  the `open-in: ` prefix, exit status 1.

## Requirements

### Dispatch by editor kind

After a successful picker selection the plugin SHALL launch a `Gui` row through
the detached GUI path and a `Terminal` row through the herdr tab request,
choosing by the row's kind with no other branching.

#### GUI row detaches

- **WHEN** the user selects a catalog row whose kind is GUI
- **THEN** the plugin locates and spawns its launcher as a detached process and
  returns without waiting for the editor to exit

#### Terminal row opens a tab

- **WHEN** the user selects a catalog row whose kind is Terminal
- **THEN** the plugin issues the herdr tab request instead of spawning a
  detached GUI process (mechanics owned by the tab capability)

### CLI discovery order

To launch a GUI row the plugin SHALL first probe the row's command names — the
bare `cmd` then each entry of `alts`, in order — on `PATH`, and only when none
probes true SHALL it probe the known absolute install locations: on macOS
`/usr/local/bin/<name>` for every command name plus the row's inner bundle CLI
at `/Applications/<stem>.app/<bundle_cli>`; on Linux `<dir>/<name>` for every
command name in each of `/usr/bin`, `/usr/snap/bin` and `/snap/bin`, in that
directory order; on other operating systems there are no absolute fallbacks. A
probe SHALL run `<candidate> --version` with both streams discarded and SHALL
count the candidate as found when it runs and exits with status 0.

#### Bare command on PATH wins

- **WHEN** the row's bare command answers `<cmd> --version` with exit 0 on
  `PATH`
- **THEN** that command is launched and no absolute fallback location is probed

#### Alias found on PATH

- **WHEN** the bare command is absent but an alias (for example `zeditor` for
  Zed) probes true on `PATH`
- **THEN** the alias is used as the launch command

#### Absolute fallback on Linux

- **WHEN** on Linux no command name probes true on `PATH` but `/snap/bin/<name>`
  probes true
- **THEN** `/snap/bin/<name>` is used as the launch command

#### Probe output is discarded

- **WHEN** a probe runs
- **THEN** the child's stdout and stderr go to the null device and only its exit
  status is observed

### argv and inherited context

A CLI launch SHALL execute the chosen command with the row's argv template from
the catalog, substituting the single `<dir>` placeholder with the resolved
workspace directory; the directory SHALL travel only as an argument. The plugin
SHALL NOT alter the child's environment or working directory: the child inherits
the picker process environment and working directory unchanged.

#### Placeholder substituted once

- **WHEN** a row with args `["-n", "<dir>"]` is launched on directory
  `/work/demo`
- **THEN** the spawned argv is `["-n", "/work/demo"]`, with the directory
  appearing exactly once across every catalog row

### macOS app-bundle fallback

When no CLI is found for a GUI row, the plugin SHALL fall back — only if the row
declares a bundle stem and that `<stem>.app` directory exists under
`/Applications` or, when `HOME` is set, under `$HOME/Applications` — to spawning
`open -n -a "<full bundle path>" <dir>`, opening a new instance of the app on
the directory. On operating systems other than macOS the bundle lookup never
matches and only the CLI path can succeed.

#### Bundle opened when no CLI exists

- **WHEN** on macOS a row such as Android Studio has no probeable CLI but its
  `.app` directory exists under `/Applications`
- **THEN** the plugin spawns `open -n -a "/Applications/<stem>.app" <dir>`

#### No bundle directory means no fallback

- **WHEN** no CLI probes true and the row's `.app` directory is absent from both
  application directories
- **THEN** the bundle fallback is not attempted and the launch fails with the
  missing-launcher error of the "Launch failure reporting" requirement below,
  naming the row's display name and bare command

### Detached spawn

The GUI launch SHALL spawn the child and return as soon as the spawn succeeds,
never waiting for its exit status; the child's stdin, stdout and stderr SHALL
all be the null device; on unix the child SHALL be placed in its own process
group, so the `SIGHUP` the pty delivers to the popup's foreground group on popup
exit does not reach the child.

#### Editor survives popup exit

- **WHEN** a GUI editor has been spawned and the picker popup then exits,
  tearing down its pty
- **THEN** the editor, being in a process group of its own led by its own pid,
  is not signalled and keeps running

#### No waiting

- **WHEN** the spawn succeeds
- **THEN** `launch_gui` returns `Ok` immediately without reading the child's
  output or waiting for it

### Launch failure reporting

When a GUI row has neither a probeable CLI nor an installed bundle, the launch
SHALL fail with an error naming the row's display name and bare command, of the
form
``cannot launch <Name>: no `<cmd>` CLI found on PATH or at the known install locations``.
When the spawn itself fails, the launch SHALL fail with an error naming the
display name, the program, and the OS error, of the form
`failed to launch <Name> with <program>: <error>`. In both cases the plugin
prints the message on stderr prefixed with `open-in: ` and exits with status 1.
Persistence of the chosen id is best-effort and runs before the launch, as
described in the last-choice-state capability.

#### Missing launcher

- **WHEN** neither a CLI nor a bundle can be located for the chosen GUI row
- **THEN** stderr shows
  ``open-in: cannot launch <Name>: no `<cmd>` CLI found on PATH or at the known install locations``
  and the process exits 1

#### Spawn error surfaces

- **WHEN** the located program cannot be spawned
- **THEN** stderr shows
  `open-in: failed to launch <Name> with <program>: <error>` and the process
  exits 1
