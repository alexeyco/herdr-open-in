# 4. Solution Strategy

Five decisions carry the goals of §1. Each is recorded with its evidence and
alternatives in [§9](architectural-decisions.md).

1. **One binary, three roles** — `src/main.rs` reads
   `HERDR_PLUGIN_ENTRYPOINT_ID` first and `HERDR_PLUGIN_ACTION_ID` only when no
   entrypoint is set; the manifest's one `command` entry serves the action and
   both panes (ADR 0001). This keeps the manifest, the build, and the error
   convention in one place.
2. **A compiled-in catalog instead of configuration** — detection probes the
   eleven rows of `src/adapters/editors.rs` in catalog order and never asks the
   user to configure anything (ADR 0002). The cost is that a new editor is a
   release.
3. **Two launch shapes** — a GUI editor is spawned detached and forgotten; a
   terminal editor is run by a second invocation of the same binary inside a
   herdr tab (ADR 0003). The picker process can close without touching either.
4. **Flows behind two ports** — the open-in flow sees the host through
   `OpenInHost` and the editor flow runs its editor through `EditorRunner`;
   adapters implement both, `anyhow` carries errors across the boundary (ADR
   0004). Every branch of the flow is unit-tested with `mockall`.
5. **The last choice is a hint, never a requirement** — it is saved only when
   there was a real choice, best effort, and an unknown saved id falls back to
   the first row (ADR 0005). A broken state directory can cost a warning line,
   never a launch.
