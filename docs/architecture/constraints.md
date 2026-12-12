# 2. Constraints

## Technical Constraints

- **Rust 1.96.1, edition 2024** — hard; `Cargo.toml` pins `rust-version` and
  `rust-toolchain.toml` the toolchain.
- **Runtime platforms Linux and macOS** — hard for what is supported; the
  manifest's `platforms = ["linux", "macos"]` lets herdr refuse the plugin
  elsewhere. Windows is only a build and test target in CI.
- **herdr >= 0.9.0** — hard; `min_herdr_version` in the manifest, which herdr
  checks when the plugin is linked or installed.
- **Plugin API v1 contracts** — hard; herdr names the role through
  `HERDR_PLUGIN_ENTRYPOINT_ID` or `HERDR_PLUGIN_ACTION_ID`, passes the workspace
  as `HERDR_PLUGIN_CONTEXT_JSON`, grants a state directory through
  `HERDR_PLUGIN_STATE_DIR`, and names its own CLI through `HERDR_BIN_PATH`. A
  pane process receives no tab or pane id, so the `workspace_id` needed to open
  a tab is read from the context JSON.
- **A popup is a pane process whose output herdr does not record** — hard; the
  picker's stderr and exit status never reach `herdr plugin log list`, only the
  action's own output does.
- **The popup closes when its command exits** — hard; the kernel then hangs up
  the popup's terminal and delivers `SIGHUP` to its foreground process group, so
  anything the picker starts must leave that group.
- **Popup geometry is fixed in the manifest** — hard; `width = 38` and
  `height = 16` cells in the `picker` pane entry bound the dialog.
- **The `plugin pane open` reply carries a tab id but no usable pane id** — hard
  for a popup; the action ignores the reply, the terminal tab is focused through
  its `tab_id`.
- **No `unsafe`** — hard; a project rule that rules out `pre_exec` and makes
  `Command::process_group` the only way to detach a child
  (`src/adapters/launch.rs`).
- **Some macOS editors ship no CLI** — hard; Android Studio has no `studio`
  command, so a bundle launch through `open` is the only way to start it.

## Organizational Constraints

- **One line per failure** — the process prints one stderr line prefixed with
  `open-in: ` and exits 1; cancellation prints nothing and exits 0.
- **Documentation in English**, formatted by Prettier at 80 columns; an edit
  that touches the README comparison re-audits it in the same change, and a
  monthly workflow checks its links (CONTRIBUTING.md).
- **Three files carry the version** — `Cargo.toml`, `Cargo.lock`, and
  `herdr-plugin.toml` must match; the release workflow's `verify` job compares
  the pushed `v<version>` tag with `Cargo.toml` and `herdr-plugin.toml`.
- **No `unwrap` or `expect` in production paths** — errors travel as
  `anyhow::Result` through features and `Result<_, String>` through adapters
  (CONTRIBUTING.md, `src/main.rs`).
- **No configuration surface** — the plugin declares no `config.toml` keys in
  its manifest, so every addition to the editor catalog ships as a release.
