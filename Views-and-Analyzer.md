# Views and Analyzer

- **🗺 Treemap** — nested rectangles, area ∝ size. Hover shows path, size/% of root, permissions, modified time. Click selects; double-click a folder drills in, double-click a file opens it. Hidden files dimmed.
- **📃 Files** — full table (name, size, % of root, type, modified, permissions, owner, hidden) sortable by name/size/modified/permissions, with text filter. Renders the first 3000 matches; refine to see more.
- **⬆ Largest** — biggest files in the current folder with proportional bars.
- **🧩 Types** — size by extension; click to filter map/lists by a type.
- **🧹 Analyzer** — cleanup advice with evidence: **Safe to delete** (caches, identical duplicates by size+content-hash, installers for apps already in `/Applications`, stale logs), **Safe to archive** (large untouched files — zips to `~/FileMapArchive`, original to Trash), **Caution** (inspect first, no one-click action), and **Kept/protected** (system paths, files inside `.app` bundles, toolchain/Python-package dirs, and anything currently open per `lsof`). Every row shows its reasons; Trash/Archive actions always confirm first. Headless: `./target/release/filemap --analyze ~/Downloads 10`.
- **🤖 Ollama + AI** — a local Ollama manager tab plus an advisory AI chat. See the README for details.

## Safety / behavior notes

- Scanning never follows symlinks unless enabled in Settings (loop-guarded by ancestor canonical paths); unreadable entries are recorded and skipped.
- Directory sizes are the sum of children; zero-size files appear in Files/Largest but have no area in the treemap.
- After rename/copy/move/create/delete, the in-memory tree is updated (no full re-scan needed); `⟳ Re-scan` refreshes from disk.
- Trash moves use rename with cross-volume copy+remove fallback.
- Destructive actions confirm first; deleting `/` is refused. On Windows the Unix chmod/hidden-flag editor is replaced by an explanation (ACLs live in Explorer Properties → Security).

Back to [[Home]].
