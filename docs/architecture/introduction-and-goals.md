# 1. Introduction and Goals

`herdr-open-in` is a herdr plugin that opens the current workspace directory in
the editor the user picks. GUI editors start as their own application; terminal
editors run in a new herdr tab. One binary plays three roles, chosen by the
entry-point variables herdr sets: the `open` action asks herdr for a picker
popup and exits, the `picker` entrypoint shows the dialog, and the `editor`
entrypoint runs one terminal editor in the foreground of its tab (`src/main.rs`,
`herdr-plugin.toml`).

## Goals

- Open the right directory — the directory resolved from the plugin context
  reaches the editor as an argument of its argv, never through a changed working
  directory or an inherited environment value.
- Never wait on an editor — a GUI launch returns once the child has detached;
  only the editor tab waits for its terminal editor, and the picker never does.
- Fail loudly before the dialog — a missing context, a missing `workspace_id`,
  or no detected editor ends the picker with exactly one line and exit status 1
  before the terminal is switched to raw mode.
- Need no configuration — every supported editor is detected from a catalog
  compiled into the binary.
- Build and test with one gate — `make check` runs format, lint, the spec check,
  80 unit tests, and the release build; CI runs the same commands on Linux,
  macOS, and Windows.

## Quality Goals

| Quality                | Concrete target, measurable                                                                                                                                       | Scenario in §10 |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Correct launch target  | The resolved directory is substituted for the row's directory placeholder in every argv; checked by feature tests against a mocked host and by adapter unit tests | Q1              |
| Launch does not wait   | A GUI child leads its own process group and is never waited on; checked by the launch adapter's `detached_child_leads_its_own_process_group`                      | Q2              |
| No editor, no dialog   | Zero detected editors produce exactly one error line and no dialog; checked by feature tests with a mocked host                                                   | Q3              |
| No broken saved choice | An unreadable or unknown last choice never fails the launch; checked by state and feature unit tests                                                              | Q4              |
| Portable code          | `cargo test --locked` passes on `ubuntu-latest`, `macos-latest`, and `windows-latest` in CI                                                                       | Q5              |

## Stakeholders

- **Users** — people who work in herdr with more than one editor installed and
  want to choose per invocation.
- **herdr** — the host that starts the three roles, draws the popup, and owns
  tabs; the plugin talks back to it only through its CLI.
- **Maintainers** — who add editors to the catalog and release new versions.
