# Contributing

## Proposing a change

1. Open an issue first for behavior changes (bug report or proposal templates).
2. Keep PRs focused; the PR template has a checklist.

## Branch naming

Use `type/<kebab-desc>` for branch names, with a type of `feat`, `fix`, `docs`,
`refactor`, `test`, or `chore`, for example `refactor/simplify-editor-picker`.

## Commit messages

Write the subject in the past tense with no conventional prefix. Keep the
subject under 72 characters and write no description body. No AI co-author
trailers.

## Validation

Run `make check` before pushing; CI runs the same commands without make. It runs
`make lint` (`cargo fmt --check` and
`cargo clippy --all-targets --locked -- -D warnings`), `make format-check`
(Prettier on every Markdown file), `make spec-check` (the specification format),
`make test` (`cargo test --locked`), and `make build` (the release build).
Format Markdown with `make format`; CI enforces the formatting check.

## Setup

- Install [rustup](https://rustup.rs); the pinned toolchain comes from
  `rust-toolchain.toml` on first build.
- herdr >= 0.9.0 for linking and testing.

## Manual smoke test

Link the working directory and drive the action. The picker needs a real
terminal, so run it through the action rather than the binary:

```sh
herdr plugin link .
make build
herdr plugin action invoke alexeyco.open-in.open
herdr plugin log list --plugin alexeyco.open-in
```

`plugin link` does not build, so rebuild after every source change. An earlier
link under the pre-rename plugin id may point at a directory that no longer
exists; unlink it with `herdr plugin unlink <id>` before linking again. The
plugin log lists the action's own exit status, stdout, and stderr, never the
popup's: to read an error raised before the dialog starts, run the built binary
from a terminal as the first entry of the
[runbook](docs/runbook/common-failures.md) shows. Unlink with
`herdr plugin unlink alexeyco.open-in`.

## Conventions

- No `unwrap`/`expect` in production paths; features return `anyhow::Result`,
  adapters `Result<_, String>`, and `main` prints one `open-in: `-prefixed line
  and exits 1.
- `#[allow(...)]` only with a comment explaining why.
- An edit that touches the README `## Comparison` section re-audits every cell
  of both tables against the linked public sources and updates the
  `All cells checked …` date in the same change. The monthly freshness workflow
  checks configured release tags, release-cell presence, and HTTP(S) link
  liveness; it does not verify the meaning of comparison claims or update the
  checked date.

## Releases

Maintainers tag `v<version>`. The version lives in three files that must match:
`Cargo.toml`, `Cargo.lock`, and `herdr-plugin.toml`; bump all three in the same
commit. The release workflow's `verify` job fails when the tag matches neither
`Cargo.toml` nor `herdr-plugin.toml`.
