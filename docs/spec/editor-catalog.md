# Editor catalog

## Purpose

The compile-time fixed set of editors the plugin can offer: nothing at runtime
adds or removes a row. The stable ids are the externally visible surface that
the picker, the tab handoff, and the last-editor state file pass around.

## Global Constraints

- Eleven entries: `zed`, `code`, `cursor`, `windsurf`, `idea`, `webstorm`,
  `pycharm`, `android-studio`, `nvim`, `vim`, `helix`.
- Every row carries a stable id, a non-empty display name, a kind of `Gui` or
  `Terminal`, a primary CLI command, an ordered list of alias command names, and
  an argv template.
- Each argv template contains the `<dir>` placeholder exactly once.
- The VS Code-family rows (`zed`, `code`, `cursor`, `windsurf`) use the
  `-n <dir>` template; the JetBrains-family rows and the terminal rows use a
  bare `<dir>`.
- `helix` has the primary command `hx`, `android-studio` has `studio`, and `zed`
  declares the alias `zeditor`.
- Entries are ordered alphabetically by display name, compared
  case-insensitively (ASCII fold, no locale collation).

## Requirements

### Catalog is compile-time fixed

The catalog SHALL be a constant list embedded at build time; the plugin SHALL
not add or remove catalog rows based on any runtime configuration, state file,
or environment variable.

#### No runtime configuration alters membership

- **WHEN** the plugin runs detection or shows the picker on any machine
- **THEN** the candidate set of editors is exactly the rows of the built-in
  catalog, and no user setting can introduce an editor that is not a catalog row

### Row shape

Every catalog row SHALL carry a stable id, a non-empty display name, a kind of
either `Gui` or `Terminal`, a non-empty primary CLI command name, an ordered
(possibly empty) list of alias command names, a non-empty argv template, and an
optional macOS bundle stem with an optional bundle-inner CLI path.

#### Structural fields are populated

- **WHEN** any catalog row is inspected
- **THEN** its `id`, `name`, `cmd`, and `args` are non-empty, and its kind is
  one of `Gui` or `Terminal`

#### Bundle fields follow kind

- **WHEN** a row's kind is `Gui`
- **THEN** the row declares a bundle stem, and when a row's kind is `Terminal`
  the row declares no bundle

#### Bundle-inner CLI is relative and paired

- **WHEN** a row records a bundle-inner CLI path
- **THEN** that path is non-empty, relative to the bundle root, and the row also
  records a bundle stem

### Single directory placeholder

Each row's argv template SHALL contain the `<dir>` placeholder exactly once;
launch code substitutes the resolved workspace directory at that element when
the editor is started.

#### Placeholder count per row

- **WHEN** any catalog row's argv template is inspected
- **THEN** exactly one element equals the `<dir>` placeholder

### Per-id kind and argv shape

The stable id of each editor SHALL be bound to a fixed kind and argv shape,
because the launch paths depend on them: the VS Code-family rows (`zed`, `code`,
`cursor`, `windsurf`) open a directory with the `-n <dir>` argv template, while
the JetBrains-family rows (`idea`, `webstorm`, `pycharm`, `android-studio`) and
the terminal rows (`nvim`, `vim`, `helix`) open it with a bare `<dir>` template.
The `helix` row's primary command is `hx`, and the `android-studio` row's
primary command is `studio`.

#### VS Code-family argv

- **WHEN** the plugin builds argv for row `zed`, `code`, `cursor`, or `windsurf`
  with a resolved directory
- **THEN** the result is `-n` followed by the directory

#### JetBrains-family and terminal argv

- **WHEN** the plugin builds argv for row `idea`, `webstorm`, `pycharm`,
  `android-studio`, `nvim`, `vim`, or `helix` with a resolved directory
- **THEN** the result is the bare directory, and the rows exec their recorded
  primary commands — `hx` for `helix` and `studio` for `android-studio`

#### Kind assignment is stable

- **WHEN** any row is consulted for its kind
- **THEN** `nvim`, `vim`, and `helix` are `Terminal` and every other catalog id
  is `Gui`

### Lookup by stable id

Resolving a catalog row by id SHALL match the id exactly against the catalog,
and an unknown id SHALL be rejected with an error that names the offending id
and lists every known catalog id.

#### Known id resolves

- **WHEN** a catalog id such as `nvim` is looked up
- **THEN** the corresponding row is returned

#### Unknown id is rejected

- **WHEN** an id that is not a catalog id is looked up
- **THEN** the lookup fails with
  ``unknown editor `<id>`; known editors: <all ids>`` listing every catalog id

### Alias command names participate in the contract

A row's alias CLI names, when it declares any, are probed after its primary
command, and the alias list SHALL be shared so that detection and GUI launch
agree on which names identify a row. Today only `zed` declares an alias
(`zeditor`, for Debian/Ubuntu packaging); every other row's probe-name list is
just its primary command.

#### Alias appended after primary command

- **WHEN** the probe-name list for row `zed` is enumerated
- **THEN** it yields `zed` first, then `zeditor`, and for row `vim` it yields
  only `vim`

#### Stable ids are the external surface

- **WHEN** the plugin persists the last choice or hands a choice to the
  terminal-editor tab
- **THEN** it uses the catalog id string unchanged, so ids form the contract
  surface for the state file and the `OPEN_IN_EDITOR` environment variable

### Catalog entries are ordered alphabetically

The catalog SHALL list its editor entries ordered by display name, compared
case-insensitively (ASCII fold, no locale collation). Only the order of the
source list changes: ids, kinds, commands, and every other per-entry field stay
as they are. The picker's display order follows from the existing "Catalog order
preserved" contract (editor-detection) and the menu's catalog-order rule, so no
other capability needs a delta.

#### Alphabetical display order

- **WHEN** the picker receives all catalog entries
- **THEN** the rows appear in the order Android Studio, Cursor, helix, IntelliJ
  IDEA, nvim, PyCharm, vim, VS Code, WebStorm, Windsurf, Zed — the catalog's
  display names in case-insensitive alphabetical order (VS Code sits between vim
  and WebStorm)
