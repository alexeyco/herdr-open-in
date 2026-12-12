# Glossary

Terms used across the herdr-open-in documentation.

- **Alias** — an extra CLI name probed after a row's primary command, such as
  `zeditor` for `zed`.
- **App bundle** — the macOS `<stem>.app` directory whose presence, together
  with the row's bundle-inner CLI path, makes a GUI editor count as installed.
- **Catalog** — the compile-time fixed list of eleven editor rows the plugin can
  offer.
- **Detached spawn** — the start of a GUI editor as a child in its own process
  group that outlives the picker popup; the plugin does not wait for it.
- **GUI editor** — a catalog row of kind `Gui`, launched detached on the
  workspace directory.
- **herdr** — the host that starts the plugin as an action or as a pane and
  whose CLI the plugin calls back through `HERDR_BIN_PATH`.
- **Installed** — said of a catalog row whose probe name runs on `PATH` or whose
  app bundle is present.
- **Last choice** — the editor id saved in the `last-editor` state file after a
  selection, used to preselect a row.
- **Picker** — the compact, borderless dialog listing the installed editors,
  shown when more than one is installed.
- **Probe name** — a CLI name tried with `<name> --version` to detect or launch
  an editor: the primary command first, then each alias.
- **Row** — one entry of the catalog: id, display name, kind, primary command,
  aliases, argv template, and optional bundle stem.
- **Terminal editor** — a catalog row of kind `Terminal`, launched inside a new
  herdr tab running the plugin's `editor` entrypoint.
