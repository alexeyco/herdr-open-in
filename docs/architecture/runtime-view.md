# 6. Runtime View

Three scenarios cover every path through the binary. Error messages are quoted
as the code prints them (`src/main.rs`, `src/adapters/`).

## Pick and Launch an Editor

The user invokes the action. The action process only orders the popup and exits;
the popup process does the work.

```mermaid
sequenceDiagram
  autonumber
  participant herdr
  participant action as action process
  participant picker as picker popup
  participant editors
  herdr ->> action: spawn with HERDR_PLUGIN_ACTION_ID and the context
  action ->> herdr: plugin pane open, entrypoint picker, placement popup, focus
  action -->> herdr: exit 0
  herdr ->> picker: spawn the popup with the context
  picker ->> editors: detect installed editors
  alt none installed
    picker -->> picker: one open-in error line, exit 1, no dialog
  else exactly one installed
    picker ->> editors: launch it without a dialog
  else several installed
    picker ->> picker: show the dialog, preselect the last choice
    picker ->> editors: launch the chosen editor
  end
```

After the selection the flow saves the choice only when there were several
editors, warns `open-in: warning: could not save the last editor: …` if that
fails, and launches. Pressing Esc prints nothing and exits 0.

## Launch a Terminal Editor in a Tab

The picker does not run a terminal editor itself. It asks herdr for a tab whose
command is this binary's `editor` entrypoint, then focuses that tab.

```mermaid
sequenceDiagram
  autonumber
  participant picker
  participant herdr
  participant pane as editor pane process
  participant term as terminal editor
  picker ->> herdr: plugin pane open, entrypoint editor, placement tab, workspace, cwd, OPEN_IN_EDITOR, OPEN_IN_DIR
  herdr -->> picker: tab id
  picker ->> herdr: tab focus the tab id
  picker -->> picker: exit 0 without waiting
  herdr ->> pane: spawn with HERDR_PLUGIN_ENTRYPOINT_ID=editor
  pane ->> pane: look the id up in the catalog, any kind
  pane ->> term: run the row's command and argv with inherited stdio
  term -->> pane: exit status
  alt status 0
    pane -->> herdr: exit 0, no output
  else status nonzero or spawn failure
    pane -->> herdr: one open-in line on stderr, exit 1
  end
```

A GUI row follows the other branch of `launch`: the CLI found by `find_cli` is
spawned detached with the row argv; without a CLI, and only on macOS, the
installed bundle is opened with `open -n -a` on the directory. When neither
exists the picker prints `cannot launch <Name>: no `<cmd>` CLI found …`, exits
1, and the popup closes.

## Run the Picker Outside a Terminal

When the binary is started with `HERDR_PLUGIN_ENTRYPOINT_ID=picker` from a plain
shell and a synthetic `HERDR_PLUGIN_CONTEXT_JSON`, the same code path runs
without the popup. Errors raised before the dialog starts — a missing context, a
missing `workspace_id`, no detected editor — print to that terminal and exit

1. This is how a picker error is read at all, because herdr records neither the
   popup's stderr nor its exit status (see the [runbook](../runbook/index.md)).
