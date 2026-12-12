# 6. Common Failures

Symptom, diagnosis, and action for every failure the plugin reports. The action
prints its own stderr to the herdr plugin log:

```sh
herdr plugin log list --plugin alexeyco.open-in
```

The picker popup does not: herdr records neither its stderr nor its exit status,
so a picker error looks like a popup that closes and nothing else. The first
entry below is the way to read such an error. There is no incident history to
rank by yet; the order follows how often each path is reached in normal use.
Sources: the failure paths of the code and the scenarios of the
[specification](../spec/index.md).

- **The popup closes and no editor opens** — symptom: the picker flashes and is
  gone; diagnosis: run the picker entrypoint from a terminal so its line is
  printed:

  ```sh
  HERDR_PLUGIN_ENTRYPOINT_ID=picker HERDR_PLUGIN_CONTEXT_JSON="{\"workspace_id\":\"ws\",\"workspace_cwd\":\"$PWD\"}" ./target/release/herdr-open-in
  ```

  action: follow the entry for the printed line; escalation: none by itself.

- **The wrong directory opens** — symptom: the editor shows another directory
  than the pane you were in; diagnosis: the plugin takes the first non-blank of
  the worktree checkout path, the workspace directory, and the focused pane's
  directory; action: focus the pane whose directory you want, then invoke the
  action again; escalation: none.
- **`no supported editor was found; install one of: …`** — symptom: the line
  above names every supported editor; diagnosis: `command -v code cursor zed`
  prints nothing for the editors you use; action: install one of the named
  editors and put its CLI on the `PATH` herdr starts the plugin with, or install
  its app in `/Applications` or `~/Applications` on macOS; escalation: none.
- **`cannot launch <Name>: no `<cmd>` CLI found …`** — symptom: the chosen GUI
  editor does not start; diagnosis: `command -v <cmd>` prints nothing; action:
  install the editor's CLI, or on macOS its app bundle, then pick it again;
  escalation: none.
- **`no directory in plugin context` or `no workspace_id in plugin context`** —
  symptom: the line ends with `invoke this action inside a workspace`;
  diagnosis: the run-aloud command above; action: invoke the action from a pane
  inside a herdr workspace, for example through its keybinding, not from a bare
  shell; escalation: none.
- **`HERDR_BIN_PATH is not set or blank; invoke this action from herdr`** —
  symptom: the line is printed and nothing opens; diagnosis:
  `echo "$HERDR_BIN_PATH"` prints nothing; action: invoke the action through
  herdr; escalation: none.
- **`neither HERDR_PLUGIN_ENTRYPOINT_ID nor HERDR_PLUGIN_ACTION_ID is set; bind `alexeyco.open-in.open` to a key in herdr or invoke it from herdr`**
  — symptom: the binary exits 1 with that line when run by hand; diagnosis: none
  needed; action: bind the action in herdr or run
  `herdr plugin action invoke alexeyco.open-in.open`; escalation: none.
- **`<Name> exited with <status>` in the editor tab** — symptom: the tab closes
  or shows the line; diagnosis: run the editor by hand in that directory, for
  example `vim "$PWD"`; action: fix the editor's installation and pick it again;
  escalation: the editor's project, not this plugin.
- **`unknown editor `<id>`; known editors: …` in the editor tab** — symptom: the
  tab prints the line and exits 1; diagnosis: none needed — the tab was started
  with an editor id that is not in this version's catalog; action: close the tab
  and pick again; when it repeats after an update, reinstall the plugin so the
  picker and the tab run the same binary; escalation: the maintainer.
- **`OPEN_IN_EDITOR is not set or blank` or `OPEN_IN_DIR is not set or blank` in
  the editor tab** — symptom: the tab exits 1 at once; diagnosis: none needed —
  the `editor` entrypoint was started without the picker's `--env` values;
  action: close the tab and pick again; escalation: the maintainer if it
  repeats.
- **The action fails with `failed to run <bin>: …`,
  `<bin> plugin pane open exited with <status>: <stderr>`, or
  `<bin> tab focus exited with <status>: <stderr>`** — symptom: the plugin log
  shows the line; diagnosis: the log command above and `herdr --version`, which
  must be 0.9.0 or newer; action: restart herdr and invoke the action again; a
  tab that opened but was not focused can be focused by hand; escalation: the
  maintainer, with the log.
- **`unknown plugin entrypoint `<id>`; expected `picker`or`editor``** — symptom:
  a pane exits 1 at once; diagnosis: compare the `id` of each `[[panes]]` entry
  in `herdr-plugin.toml` with the two names in the line; action: reinstall the
  plugin from a release; escalation: the maintainer.
- **The last choice is not remembered** — symptom: the dialog starts at the
  first row every time; diagnosis: the run-aloud command prints
  `open-in: warning: could not save the last editor: …`; action: none needed —
  the launch still happens; check that herdr grants the plugin a state
  directory; escalation: the maintainer.
