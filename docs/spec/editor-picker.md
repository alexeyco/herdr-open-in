# Editor picker

## Purpose

Lets the user pick one of the available editors in a compact dialog. With a
single available editor the dialog is skipped and that editor launches directly.

## Global Constraints

- Dialog: compact, borderless, 38 columns wide, terminal-default colors, one
  blank row above and below the list; the selected row begins with `›`; no help
  footer and no last-used marker.
- Controls: Up, Down, Enter, and Escape; `j`, `k`, and `q` are not controls.
- Preselect: the editor whose id matches the persisted last choice, otherwise
  the first editor.
- An empty editor list is an error before rendering; cancellation exits
  successfully without output; picker errors exit with a nonzero status.

## Requirements

### Compact picker dialog

The picker SHALL render the available editor choices as a compact, borderless
list with terminal-default colors and basic selected-row styling. The popup
SHALL be 38 columns wide and SHALL include one blank row above and below the
list. The selected row SHALL begin with `›`. The picker SHALL omit the help
footer and last-used marker. Rendering and selection SHALL be testable
independently, including rendering without a live terminal.

#### Render choices in a test backend

- **WHEN** the renderer receives multiple editor names and a selected index
  without a live terminal
- **THEN** the rendered output contains the names in order and distinguishes the
  selected row

#### Render without herdr theme configuration

- **WHEN** the picker renders a dialog while herdr theme configuration is
  missing, malformed, or names any theme
- **THEN** it does not read that configuration and uses terminal-default colors
  with no help footer or last-used marker

#### Keep selection visible in long lists

- **WHEN** the editor list exceeds the available terminal area and selection
  moves through it
- **THEN** the list keeps the selected editor visible

### Selection controls

The picker SHALL handle Up and Down by moving the selected row one position
within the list bounds, Enter by selecting the highlighted editor, and Escape by
cancelling. It SHALL NOT treat `j`, `k`, or `q` as controls. Selection updates
SHALL be testable independently from rendering.

#### Move down and select

- **WHEN** the user presses Down and then Enter while the first of multiple rows
  is selected
- **THEN** the picker returns the second editor

#### Movement stays within list bounds

- **WHEN** the user presses Up at the first row or Down at the last row
- **THEN** the selected row remains unchanged

#### Escape cancels without launching

- **WHEN** the user presses Escape while the dialog is open
- **THEN** the picker returns a cancelled outcome and the caller does not launch
  an editor

#### Unsupported keys have no effect

- **WHEN** the user presses `j`, `k`, or `q`
- **THEN** the selection does not move and the picker does not cancel

### Dialog routing and last-choice behavior

The caller SHALL launch the only available editor directly without opening the
dialog. When multiple editors are available, it SHALL open the dialog and
preselect the editor whose id matches the persisted last choice; when no id
matches or no last choice exists, it SHALL select the first editor. On
selection, the caller SHALL preserve the existing best-effort last-choice save
and editor-launch flow.

#### Launch a single available editor directly

- **WHEN** exactly one editor is available
- **THEN** the caller launches it without rendering or entering the picker
  dialog

#### Open the dialog for multiple editors

- **WHEN** more than one editor is available
- **THEN** the caller opens the picker dialog and waits for selection or
  cancellation

#### Preselect the matching last choice

- **WHEN** multiple editors are available and the persisted last-choice id
  matches one editor
- **THEN** that editor is selected initially

#### Default to the first editor

- **WHEN** multiple editors are available and no persisted last-choice id
  matches
- **THEN** the first editor is selected initially

#### Save and launch the selected editor

- **WHEN** the user selects an editor from the dialog
- **THEN** the caller saves the choice best-effort and launches that editor

### Terminal lifecycle

On supported runtime platforms, the picker SHALL use a terminal UI library, not
project code, for input, rendering, terminal lifecycle, and terminal sizing. It
SHALL NOT invoke `stty`, parse terminal escape sequences in project code, or
implement a project-owned frame-sizing or scroll-window system. The terminal
SHALL be restored before the picker returns after selection, cancellation, or
input/rendering failure.

#### Restore the terminal on exit

- **WHEN** the dialog returns after selection, cancellation, or an
  input/rendering error
- **THEN** terminal state is restored before the caller continues

### CI target coverage

The picker implementation and its tests SHALL compile and run on every current
CI target, including Windows.

#### Build and test on every CI target

- **WHEN** CI builds and tests the picker on any current target, including
  Windows
- **THEN** the picker implementation and its platform-independent tests compile
  and pass

### Runtime plugin platforms

Runtime plugin support SHALL remain limited to Linux and macOS, as declared in
`herdr-plugin.toml`.

#### Preserve runtime plugin platforms

- **WHEN** the plugin manifest declares supported runtime platforms
- **THEN** it continues to list Linux and macOS only

### Picker outcomes

The picker SHALL return the selected editor on Enter, a cancelled outcome on
Escape, and an error when terminal setup, input, or rendering fails. An empty
editor list SHALL return an error before rendering. The caller SHALL exit
successfully without output on cancellation and SHALL report picker errors with
a nonzero exit status.

#### Reject an empty list before rendering

- **WHEN** the picker receives an empty editor list
- **THEN** it returns an error and writes no dialog frame

#### Report terminal errors to the caller

- **WHEN** terminal setup, input, or rendering fails
- **THEN** the caller reports the picker error and exits with a nonzero status
