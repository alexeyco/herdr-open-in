# Behavior specification

What `herdr-open-in` does, as observable scenarios: how herdr registers and
starts it, which editors it finds, how the user picks one, and how it launches.
Terms are in the [glossary](../glossary.md).

## Capabilities

- [Editor catalog](editor-catalog.md) — the fixed set of eleven offered editors
  and their ids, kinds, and argv shapes
- [Editor detection](editor-detection.md) — finds which catalog editors are
  installed, by CLI probe or macOS app bundle
- [Editor launch](editor-launch.md) — launches the chosen GUI editor detached,
  or hands a terminal editor to herdr
- [Editor picker](editor-picker.md) — picks an editor in a compact dialog, or
  launches the only one directly
- [herdr pane control](herdr-pane-control.md) — opens the editor tab and the
  picker popup through herdr and focuses the new tab
- [Last choice state](last-choice-state.md) — remembers the last chosen editor
  id in the plugin state directory
- [Plugin registration](plugin-registration.md) — the manifest, the entrypoint
  and action dispatch, and the error convention
- [Public positioning](public-positioning.md) — the sourced README comparison
  with other editor-launch plugins and its monthly freshness check
- [Terminal editor execution](terminal-editor-exec.md) — runs the chosen
  terminal editor in the foreground inside its herdr tab
- [Workspace context](workspace-context.md) — reads the open directory and the
  workspace id from the herdr plugin context

## Out of Scope

- Installing or configuring editors: detection only finds what is already
  installed.
- Extending the catalog at runtime: the set of editors is fixed at build time.
- The lifecycle of a pane after herdr has acknowledged the request: the pane
  belongs to herdr.
- Validating the saved last choice against the currently detected editors.
