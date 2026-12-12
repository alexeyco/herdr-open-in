# 5. Building Block View

## Level 1: Container

The plugin is a single executable plus one state file. herdr starts it three
ways and is the only thing it calls back into.

```mermaid
flowchart TB
  herdr[herdr] -->|spawns the action, the popup, and the tab| Binary[herdr-open-in]
  Binary -->|plugin pane open, tab focus through HERDR_BIN_PATH| herdr
  Binary -->|writes and reads| Last["HERDR_PLUGIN_STATE_DIR/last-editor"]
  Binary -->|spawns detached| GUI[GUI editor]
  Binary -->|runs in the foreground| Term[terminal editor]
```

| Container               | Technology | Responsibility                                         |
| ----------------------- | ---------- | ------------------------------------------------------ |
| `herdr-open-in`         | Rust       | All three roles: action, picker popup, editor tab      |
| `last-editor` file      | plain text | The id of the last chosen editor; one line             |
| GUI editor process      | external   | Opens the directory; outlives the popup                |
| terminal editor process | external   | Runs inside the tab; its exit status becomes the tab's |

## Level 2: Components

```mermaid
flowchart TB
  main["main: role dispatch and error line"] --> OpenIn["open-in flow (features)"]
  main --> Editor["editor flow (features)"]
  Catalog["editors, context, state adapters"]
  Launch["launch and editor process adapters"]
  Picker["picker dialog and tab adapters"]
  OpenIn --> Catalog
  OpenIn --> Launch
  OpenIn --> Picker
  Editor --> Catalog
  Editor --> Launch
```

| Component                            | Files                                               | Responsibility                                                                          |
| ------------------------------------ | --------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Role dispatch                        | `src/main.rs`                                       | Maps the entry-point variables to a role and prints the single `open-in: ` error line   |
| Open-in flow                         | `src/features/open_in.rs`                           | Resolve the workspace, detect editors, select one, save the choice, launch              |
| Editor flow                          | `src/features/editor.rs`                            | Look the editor id up in the catalog and build its argv                                 |
| Editors, context, and state adapters | `src/adapters/editors.rs`, `context.rs`, `state.rs` | The catalog and detection; context JSON parsing; the `last-editor` file                 |
| Launch adapters                      | `src/adapters/launch.rs`, `editor_process.rs`       | Find a CLI or bundle and spawn detached; run a terminal editor in the foreground        |
| Picker and tab adapters              | `src/adapters/picker.rs`, `tab.rs`, `open_in.rs`    | The ratatui dialog; `plugin pane open` and `tab focus`; the `OpenInHost` implementation |

### Interfaces Between Components

- **`OpenInHost`** (`src/features/open_in.rs`) — what the open-in flow needs
  from its surroundings: `workspace`, `editors`, `last_choice`, `pick`,
  `save_choice`, `launch`, and `warn`. `src/adapters/open_in.rs` implements it
  over the adapters above; tests mock it with `mockall`.
- **`EditorRunner`** (`src/features/editor.rs`) — runs one catalog row with a
  prepared argv; `src/adapters/editor_process.rs` implements it over
  `std::process::Command`.
- **`mode_from`** (`src/main.rs`) — the pure function from the two entry-point
  values to the role; unit-tested for precedence and the unbound case.

### Owned Data

The plugin owns one file, `last-editor` in `HERDR_PLUGIN_STATE_DIR`. It holds a
single editor id followed by a newline and is replaced through a sibling
temporary file and a rename, so a crash leaves either the old or the new value,
never a partial one (`src/adapters/state.rs`).
