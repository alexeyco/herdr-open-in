# 3. Context and Scope

## Business Context

The user works inside herdr and wants the workspace open in one of several
installed editors. herdr starts the plugin; the plugin finds out which editors
exist, asks the user when the choice is not obvious, and starts the chosen one
on the workspace directory. Terminal editors can only run inside a herdr tab, so
the plugin asks herdr for that tab.

```mermaid
flowchart LR
  subgraph business[Business context]
    User([User])
    GUI[GUI editor]
    Term[Terminal editor]
    Dir[(Workspace directory)]
  end
  subgraph technical[Technical context]
    herdr[herdr host and CLI]
    Bundles[PATH, install locations, app bundles]
    State[last-editor file]
  end
  Plugin[herdr-open-in]
  User -->|invokes the action and picks an editor| Plugin
  herdr -->|starts the action, the picker popup, and the editor tab| Plugin
  Plugin -->|plugin pane open, tab focus| herdr
  Plugin -->|spawns detached, never waits| GUI
  Plugin -->|runs in the foreground of its tab| Term
  GUI -->|opens| Dir
  Term -->|opens| Dir
  Plugin -->|probes| Bundles
  Plugin -->|reads and writes| State
```

| Element                              | Responsibility                                                            |
| ------------------------------------ | ------------------------------------------------------------------------- |
| User                                 | Invokes the `open` action and chooses an editor in the picker             |
| herdr                                | Starts the three roles, draws the popup, owns tabs, records action output |
| GUI editor                           | Opens the directory passed as an argument, in its own process             |
| Terminal editor                      | Opens the directory inside its herdr tab and exits when the user quits    |
| Workspace directory                  | The checkout, workspace, or focused-pane directory the plugin resolves    |
| PATH, install locations, app bundles | What editor detection probes                                              |
| last-editor file                     | The saved choice the picker preselects, owned by the plugin               |

## Technical Context

herdr sets the entry-point variables and passes the context as JSON on the
command line's environment. The plugin calls back only through the herdr CLI at
`HERDR_BIN_PATH`. The editor tab receives its two values, `OPEN_IN_EDITOR` and
`OPEN_IN_DIR`, through `--env` on `plugin pane open`.

```mermaid
flowchart TB
  herdr[herdr]
  Env["entry-point variables and HERDR_PLUGIN_CONTEXT_JSON"]
  CLI["herdr CLI at HERDR_BIN_PATH"]
  State["HERDR_PLUGIN_STATE_DIR/last-editor"]
  FS["PATH, known install locations, /Applications"]
  GUI[GUI editor process]
  Term[terminal editor process]
  Tty[popup terminal: stdin and stdout]
  herdr -->|spawns the action, the popup, and the tab| Plugin[herdr-open-in]
  herdr --> Env
  Plugin -->|reads| Env
  Plugin -->|plugin pane open, tab focus| CLI
  Plugin -->|reads and writes atomically| State
  Plugin -->|probes executables and bundles| FS
  Plugin -->|spawns detached with argv and null stdio| GUI
  Plugin -->|spawns in the foreground with inherited stdio| Term
  Plugin -->|raw mode and key events through crossterm| Tty
```

| Interface                       | Direction       | Content                                                                 |
| ------------------------------- | --------------- | ----------------------------------------------------------------------- |
| Entry-point variables           | in              | `HERDR_PLUGIN_ENTRYPOINT_ID` or `HERDR_PLUGIN_ACTION_ID` names the role |
| `HERDR_PLUGIN_CONTEXT_JSON`     | in              | `workspace_id` and the directory fields the plugin resolves             |
| `HERDR_PLUGIN_STATE_DIR`        | in              | Directory for the `last-editor` file                                    |
| herdr CLI                       | out             | `plugin pane open` for the popup and the tab, `tab focus` for the tab   |
| `OPEN_IN_EDITOR`, `OPEN_IN_DIR` | in, editor role | The chosen editor id and the directory, set through `--env`             |
| Editor argv                     | out             | The row's arguments with the directory placeholder substituted          |
| Popup terminal                  | in, out         | Raw-mode keys and the rendered list                                     |

## Scope

In scope: the three roles, editor detection from the catalog, the picker dialog,
the GUI launch with its macOS bundle fallback, the terminal editor tab, and the
saved last choice.

Out of scope: installing editors, configuring them, binding the action to a key,
and running on Windows.
