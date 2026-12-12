# Detect editors from a compiled-in catalog

## Context

The plugin promises to open the workspace in an editor the user picks. It could
keep a user-maintained list of editors in a configuration file, or know the
supported editors itself.

## Decision

The catalog is a constant table in `src/adapters/editors.rs`: eleven rows, each
with an id, display name, kind (GUI or terminal), command, aliases, arguments,
install locations, and, for some macOS apps, a bundle name. Detection probes
every row on the host and returns the installed ones in catalog order. The
plugin declares no configuration keys; nothing in the manifest lets a user add
or change a row.

## Status

Accepted. Reconstructed on 2026-12-12 from `src/adapters/editors.rs`,
`herdr-plugin.toml`, and the editor catalog and detection specifications.

## Consequences

- Zero configuration: the first invocation works and lists exactly what is
  installed.
- The dialog order, the error that lists supported editors, and the fallback to
  the first row all derive from one table.
- A new editor, or a changed install location, is a code change and a release.
- An editor nobody anticipated cannot be opened, even when installed.
