# 10. Quality Requirements

Each scenario names its measurement. All of them run inside `make check`; the
full suite finished in 0.01 s on the machine this document was written on.

## Q1 — The launch target is the resolved directory

The open-in flow passes the resolved directory to `launch` with the selected
row, and the argv builders substitute it for the placeholder. Feature tests
against a mocked `OpenInHost` assert what `launch` receives; the editor flow's
`editor_arguments_substitute_the_directory` covers the substitution, and the
launch adapter's platform-gated `find_cli_falls_back_to_…` tests cover CLI
discovery. The bundle argv (`open -n -a`) is read from the code, not asserted by
a test.

## Q2 — A GUI launch does not wait

`spawn_detached` builds the command with `process_group(0)` and null stdio,
spawns it, and returns. The launch adapter's
`detached_child_leads_its_own_process_group` test spawns a child through that
builder and checks its process group id.

## Q3 — No editor means no dialog

With an empty detection result the flow returns the
`no supported editor was found; install one of: …` error before `pick` is
called; the feature tests assert that the host's `pick`, `save_choice`, and
`launch` are never touched.

## Q4 — A broken saved choice never blocks a launch

A missing, blank, or unreadable `last-editor` file yields no preselection; an id
that is not in the detected rows selects the first row. The state adapter's
`missing_file_is_none` and `blank_file_is_none` and the picker's
`initial_selection_uses_matching_id_and_defaults_to_first` cover the stored
side; `multiple_editors_preselect_save_best_effort_and_launch` covers a failed
save, which only produces a warning.

## Q5 — The code is portable

`cargo test --locked` and `cargo build --release --locked` run on
`ubuntu-latest`, `macos-latest`, and `windows-latest` in CI;
`cargo clippy --all-targets --locked -- -D warnings` and `cargo fmt --check` run
on Linux.

## Documentation Quality

Markdown is checked by Prettier at 80 columns and the specification format by
`scripts/spec-check.mjs`; both run in `make check` and in CI.
