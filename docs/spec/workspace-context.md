# Workspace context

## Purpose

Turns the JSON herdr passes in `HERDR_PLUGIN_CONTEXT_JSON` into the two facts
the plugin needs: the directory to open and the workspace to open a tab in.
Missing, blank, or malformed input is an error, never a default.

## Global Constraints

- Open directory: the first present, non-blank string among
  `worktree.checkout_path`, `workspace_cwd`, and `focused_pane_cwd`, trimmed.
- `workspace_id` is mandatory.
- Error texts: `HERDR_PLUGIN_CONTEXT_JSON is not set or blank`,
  `no directory in plugin context; invoke this action inside a workspace`,
  `no workspace_id in plugin context; invoke this action inside a workspace`,
  `invalid plugin context JSON: <error>`.

## Requirements

### Picker mode requires the context variable

The picker flow SHALL require `HERDR_PLUGIN_CONTEXT_JSON`; a value that is unset
or blank (after trimming) is an error naming the variable
("HERDR_PLUGIN_CONTEXT_JSON is not set or blank").

#### Context variable absent

- **WHEN** the picker entrypoint runs without `HERDR_PLUGIN_CONTEXT_JSON` set,
  or with it set to whitespace only
- **THEN** the process fails with the error naming the variable and exits under
  the `open-in: ` / exit-1 convention

### Directory resolution chain

The plugin SHALL resolve the open directory as the first present, non-blank
string among `worktree.checkout_path`, `workspace_cwd`, and `focused_pane_cwd`,
in that order, and SHALL yield that value trimmed (leading and trailing
whitespace removed); a non-string or whitespace-only value counts as absent and
the chain falls through. When no candidate yields a value the plugin SHALL
report "no directory in plugin context; invoke this action inside a workspace".

#### Checkout path wins

- **WHEN** the context JSON carries a non-blank `worktree.checkout_path`
- **THEN** that value is used even when `workspace_cwd` and `focused_pane_cwd`
  are also present

#### Fallback and fall-through

- **WHEN** `worktree.checkout_path` is missing, whitespace-only, or not a string
- **THEN** `workspace_cwd` is used, and failing that `focused_pane_cwd`

#### No usable candidate

- **WHEN** all three candidates are absent or blank
- **THEN** the plugin reports the no-directory error and does not open anything

### Workspace id is mandatory

The plugin SHALL read `workspace_id` as a string from the same context JSON; a
missing, non-string, or whitespace-only value is reported as "no workspace_id in
plugin context; invoke this action inside a workspace".

#### Valid workspace id

- **WHEN** the context JSON contains a non-blank string `workspace_id`
- **THEN** that value (trimmed) is returned for use as the tab target

#### Invalid workspace id

- **WHEN** `workspace_id` is absent, a number, or whitespace only
- **THEN** the plugin reports the no-workspace-id error

### Context JSON parsing

The plugin SHALL parse the context as JSON and report malformed input as
"invalid plugin context JSON: <error>"; valid JSON string escapes SHALL be
decoded, including backslashes and unicode, so paths like `C:\\Users\\caf\u00e9`
resolve to the intended filesystem path.

#### Malformed JSON

- **WHEN** `HERDR_PLUGIN_CONTEXT_JSON` does not contain valid JSON
- **THEN** the plugin fails with the invalid-JSON error embedding the parser's
  message

#### Escaped path decoding

- **WHEN** the directory value in the JSON contains escape sequences
- **THEN** the resolved directory is the unescaped string as the filesystem sees
  it
