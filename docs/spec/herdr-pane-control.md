# herdr pane control

## Purpose

Defines how the plugin calls back into herdr to ask for panes, and where that
responsibility ends: once herdr has acknowledged the request, the pane itself
belongs to herdr.

## Global Constraints

- The herdr binary is addressed only through `HERDR_BIN_PATH`, and every request
  runs as an exact argv array without a shell.
- Error when `HERDR_BIN_PATH` is unset or blank:
  `HERDR_BIN_PATH is not set or blank; invoke this action from herdr`.
- Terminal tab:
  `$HERDR_BIN_PATH plugin pane open --plugin alexeyco.open-in --entrypoint editor --placement tab --workspace <workspace_id> --cwd <dir> --env OPEN_IN_EDITOR=<editor_id> --env OPEN_IN_DIR=<dir>`.
- Picker popup:
  `$HERDR_BIN_PATH plugin pane open --plugin alexeyco.open-in --entrypoint picker --placement popup --focus`.
- Tab success requires a non-blank pane id at `/result/plugin_pane/pane/pane_id`
  and tab id at `/result/plugin_pane/pane/tab_id`, then
  `$HERDR_BIN_PATH tab focus <tab_id>` must exit zero.

## Requirements

### Herdr binary resolved only from HERDR_BIN_PATH

The plugin SHALL resolve the herdr binary exclusively from `HERDR_BIN_PATH`,
trimming the value; unset, empty, or whitespace-only is an error naming the
variable and the remedy, of the form
`HERDR_BIN_PATH is not set or blank; invoke this action from herdr`. A bare
`herdr` command is never assumed.

#### Path provided with surrounding whitespace

- **WHEN** `HERDR_BIN_PATH` is set with padding whitespace
- **THEN** the trimmed value is used as the executable path

#### Path missing

- **WHEN** any pane-open call is attempted without a usable `HERDR_BIN_PATH`
- **THEN** the plugin fails with the error naming the variable

### Terminal-tab pane open argv

The plugin SHALL open a terminal editor by executing
`$HERDR_BIN_PATH plugin pane open --plugin alexeyco.open-in --entrypoint editor --placement tab --workspace <workspace_id> --cwd <dir> --env OPEN_IN_EDITOR=<editor_id> --env OPEN_IN_DIR=<dir>`
as an exact argv sequence, each value its own element (argv-exec, no shell, so
directories with spaces pass unquoted). The `--plugin` value is the manifest
plugin id. The `OPEN_IN_*` names are custom because `--env` cannot override
herdr-managed `HERDR_*` variables.

#### argv shape

- **WHEN** a terminal editor is chosen for workspace `ws-1` on `/home/u/demo`
- **THEN** the spawned argv is exactly
  `plugin pane open --plugin alexeyco.open-in --entrypoint editor --placement tab --workspace ws-1 --cwd /home/u/demo --env OPEN_IN_EDITOR=<id> --env OPEN_IN_DIR=/home/u/demo`
  in that order

#### Directory containing spaces

- **WHEN** the resolved directory is `/tmp/x y`
- **THEN** it travels as one argv element and both the `--cwd` value and the
  `OPEN_IN_DIR=/tmp/x y` env value carry it verbatim, with no shell quoting

#### Terminal editor tab receives focus

- **WHEN** the plugin opens a tab for `nvim`, `vim`, or `helix`
- **THEN** the newly opened terminal editor tab is active and receives keyboard
  input focus

### Picker popup pane open argv

The plugin SHALL open the picker by executing
`$HERDR_BIN_PATH plugin pane open --plugin alexeyco.open-in --entrypoint picker --placement popup --focus`,
and SHALL treat the call as successful on any zero exit status: a popup response
carries no pane id, so only the exit status is checked.

#### Popup request accepted

- **WHEN** herdr exits 0 after the popup request
- **THEN** the action mode completes without parsing a pane id from stdout

#### Second popup while one is open

- **WHEN** herdr rejects the popup request (e.g. `ui_busy` because another popup
  is already open)
- **THEN** the plugin surfaces herdr's own error text through the failure
  formatting below

### Tab success requires a pane id

For the terminal-tab call the plugin SHALL parse herdr's stdout JSON and require
a non-blank string at `/result/plugin_pane/pane/pane_id`. On a zero exit the
parsed response's `error` field is checked before the pane id: an `error` in the
response is reported with herdr's own wording even when the exit status said
success. Only when the response carries no error does a missing or blank pane id
produce an error naming the missing JSON path and embedding the raw stdout, and
malformed JSON an error naming the response as invalid and embedding the
parser's message (of the forms "herdr response has no
result.plugin_pane.pane.pane_id: <stdout>" and "invalid herdr response:
<error>"). After a valid pane id is acknowledged, the plugin SHALL require a
non-blank string at `/result/plugin_pane/pane/tab_id`, alongside the pane id. A
missing or blank tab id SHALL produce an error naming the JSON path and
embedding raw stdout. The plugin SHALL invoke
`$HERDR_BIN_PATH tab focus <tab_id>` and SHALL return success only after that
command exits zero. On a non-zero exit, the plugin SHALL report the herdr binary
path, exit status, and trimmed stderr.

#### Acknowledged tab

- **WHEN** stdout is
  `{"result":{"plugin_pane":{"pane":{"pane_id":"pane-42","tab_id":"tab-1"}}}}`-shaped
  JSON and `herdr tab focus tab-1` exits zero
- **THEN** the plugin accepts the pane and tab ids, focuses `tab-1`, and returns
  success

#### Success exit without pane id

- **WHEN** herdr exits 0 with JSON lacking the pane id path or with a
  whitespace-only id, and the response carries no `error` field
- **THEN** the plugin reports an error naming the pane-id JSON path and the raw
  stdout without invoking the focus command

#### Success exit without tab id

- **WHEN** herdr exits 0 with a valid pane id but JSON lacks
  `/result/plugin_pane/pane/tab_id` or contains a whitespace-only tab id
- **THEN** the plugin reports an error naming the tab-id JSON path and raw
  stdout without invoking the tab-focus command

### Failure formatting from herdr responses

On a non-zero exit the plugin SHALL format the failure from herdr's own output:
an `error` object with `code` and `message` becomes "herdr reported error
<code>: <message>" (code only when the message is absent; `unknown` when the
code is absent); a bare `error` string becomes "herdr reported error: <text>";
otherwise the status and trimmed stderr become "<bin> plugin pane open exited
with <status>: <stderr>". A failure to spawn herdr at all is "failed to run
<bin>: <err>".

#### Structured error response

- **WHEN** herdr exits non-zero with stdout carrying
  `{"error":{"code":"plugin_not_found","message":"no such plugin"}}`
- **THEN** the reported message names the code and herdr's message

#### Error object without message

- **WHEN** the `error` object has a `code` but no usable `message`
- **THEN** the reported message states the code alone, and a missing code is
  reported as `unknown`

#### Unparseable failure output

- **WHEN** herdr exits non-zero and stdout is not JSON with an `error` key
- **THEN** the message carries the binary path, exit status, and trimmed stderr

### Terminal-tab focus command argv

After the terminal-tab pane-open response contains a valid tab id, the plugin
SHALL execute `$HERDR_BIN_PATH tab focus <tab_id>` as exact argv elements,
without a shell. Exit zero SHALL complete successfully. A non-zero exit SHALL
report the herdr binary path, status, and trimmed stderr. The terminal-tab
pane-open request SHALL omit `--focus`; the picker popup keeps its existing
`--focus` option.

#### Focus acknowledged tab

- **WHEN** the pane-open response contains tab id `tab-1` and herdr exits zero
  for `tab focus tab-1`
- **THEN** the plugin completes successfully after invoking the focus command
  with `tab-1` as one argv element

#### Focus command rejected

- **WHEN** herdr exits non-zero for `tab focus tab-1`
- **THEN** the plugin reports the herdr binary path, exit status, and trimmed
  stderr

#### Focus after acknowledged terminal tab

- **WHEN** herdr acknowledges a terminal tab with valid pane and tab ids
- **THEN** the plugin invokes `tab focus <tab_id>` after parsing the open
  response and before the action returns success
