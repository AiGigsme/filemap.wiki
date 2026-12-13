# Architecture

One Rust crate, GUI and model kept apart so the logic is testable headless (`cargo test`):

| Module | Role |
|---|---|
| `src/main.rs` | egui UI: treemap/files/largest/types views, toolbar, inspector, settings |
| `src/model.rs` | Filesystem scan model + file operations. GUI-free so everything is unit-testable against temp dirs (sizes apparent + on-disk blocks, hidden/symlink handling, capped recorded errors, cancel) |
| `src/treemap.rs` | Squarified treemap layout (Bruls/Huizing/van Wijk): rectangles proportional to file size, grouped into rows with near-square aspect ratios |
| `src/analyzer.rs` | Delete/archive advisor: classifies scanned files with evidence. Rules are ordered — hard protections (system paths, app bundles, currently-open files) always win over delete/archive hints |
| `src/ollama.rs` | Minimal Ollama HTTP client (stdlib TCP) + model manager. Deletion goes through the server's `DELETE /api/delete`, which removes the manifest and only the blobs no other model uses |
| `src/update.rs` | Manual update check against a configured JSON endpoint — nothing downloads or installs automatically; the user clicks through |

Key behaviors: after rename/copy/move/create/delete the in-memory tree is updated (no full re-scan needed; `⟳ Re-scan` refreshes from disk); scan warnings are listed, not fatal; partial results are kept when a scan is cancelled or hits the entry limit.

Back to [[Home]].
