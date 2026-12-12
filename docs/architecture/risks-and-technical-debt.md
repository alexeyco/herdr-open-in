# 11. Risks and Technical Debt

Each entry names what could go wrong, what it would cost, and how it is handled
today.

- **Picker errors are invisible in herdr** — the popup's stderr and exit status
  are not recorded, so a user sees the popup close and nothing else. Cost: a
  failure looks like silence. Handled by the run-aloud procedure in the
  [runbook](../runbook/common-failures.md); not fixable inside the plugin.
- **Windows is built but not supported** — CI compiles and tests the plugin on
  `windows-latest`, while the manifest lists only Linux and macOS. Cost: a false
  sense of coverage for the one path that cannot be tested there, the detached
  launch through a process group. Accepted; the manifest keeps herdr from
  installing it on Windows.
- **A new editor needs a release** — the catalog is compiled in, so a popular
  editor that is missing waits for the next version (ADR 0002). Accepted.
- **Bundle fallback depends on vendors' install layouts** — the macOS fallback
  looks for a bundle with a known name under `/Applications` or
  `~/Applications`; a vendor renaming its app breaks that one row. Cost: one
  editor falls back to its CLI error. Accepted; the error names the editor.
- **Popup size is fixed and untested** — the manifest's 38 × 16 cells bound the
  dialog, and the rendering tests run on a 30 × 3 `TestBackend` to prove
  scrolling, not the manifest size. Cost: a layout regression at 16 rows would
  ship unnoticed. Tracked as a gap, no issue filed.
- **Verified against herdr 0.9 only** — the pane-open reply format, the popup's
  process-group behavior, and `--env` handling were read against herdr 0.9.x.
  Cost: a herdr change breaks the tab path. Mitigated by `min_herdr_version`.
- **Two versions of the same error text** — the specification quotes every
  message verbatim and the code prints it; the exact-string audit of 2026-12-12
  found no divergence, but nothing in `make check` compares the two over time.
  Accepted: the comparison is manual.
- **The bundle argv is untested** — `open -n -a <bundle> <dir>` is built by a
  plain function with no test, and can run only on macOS. Cost: a regression in
  the bundle path would surface only on a Mac without the editor's CLI. Accepted
  as a small, stable function.
