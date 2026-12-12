# herdr-open-in

A herdr plugin that opens the current workspace in the editor you pick. Behavior
is documented in [README.md](README.md) and [docs/spec/](docs/spec/index.md),
how the plugin is built in [docs/architecture/](docs/architecture/index.md), and
what to do when it misbehaves in the [runbook](docs/runbook/index.md); the
contributor workflow is in [CONTRIBUTING.md](CONTRIBUTING.md). Rust; sources
under `src/`; the editor catalog lives in `src/adapters/editors.rs`.

## Working in this repository

- Runtime dependencies: `anyhow`, `ratatui`, and `serde_json`. Decisions live in
  `src/features/` (flows over the `OpenInHost` and `EditorRunner` ports) and
  system calls in `src/adapters/`; feature tests use `mockall` mocks.
- The version appears in `Cargo.toml` and `herdr-plugin.toml`; keep both in sync
  (release tags verify both).
- Build the release binary before `herdr plugin link` testing; a linked plugin
  does not rebuild itself.
- The qualified action id is `alexeyco.open-in.open`; it opens the picker as a
  `popup` pane through the `picker` entrypoint, and a terminal editor runs the
  `editor` entrypoint in a new `tab`. The picker is reachable only through the
  popup: running the binary with neither `HERDR_PLUGIN_ENTRYPOINT_ID` nor
  `HERDR_PLUGIN_ACTION_ID` set exits 1 with
  `neither HERDR_PLUGIN_ENTRYPOINT_ID nor HERDR_PLUGIN_ACTION_ID is set`.
- The picker is a ratatui dialog in `src/adapters/picker.rs` that enables
  crossterm raw mode. CI runs the test matrix on `windows-latest` too.
- A GUI row is launched from its CLI when one is found; failing that, its macOS
  app bundle is opened with `open -n -a` (Android Studio ships no `studio` CLI,
  so it needs the bundle). See `src/adapters/launch.rs`.
- If the plugin ever needs to call back into herdr, use `HERDR_BIN_PATH`, not a
  bare `herdr`.
- `min_herdr_version` is checked against the running herdr binary; an older
  local herdr refuses to link.
- Dev loop: `herdr plugin link .`, then
  `herdr plugin action invoke alexeyco.open-in.open`.
  `herdr plugin log list --plugin alexeyco.open-in` lists the plugin's action
  records (the `alexeyco.open-in.open` invocation's exit status, stdout and
  stderr), not the popup pane's stderr. Rebuild before invoking; `plugin link`
  does not build.
- `docs/spec/` is the behavior contract: record a behavior change in the spec in
  the same change as the code, and keep each requirement backed by a test;
  `make spec-check` fails when a file violates the format.

## Checks

- Run `make check` before reporting a change as verified; CI runs the same
  commands without make. It runs `make lint`, `make format-check`,
  `make spec-check`, `make test`, and `make build`.
- `make format` rewrites every Markdown file; prose is hard-wrapped at 80
  columns.

## Git boundaries

- Commit, push, merge, and tag only on the user's explicit request.
