# Troubleshooting

## A first whole-home scan is slow, or some folders error

Expected on a first scan: protected folders (Full Disk Access / TCC on macOS) are counted and listed, not fatal — unreadable entries are recorded and skipped, and the ⚠ errors window walks you through granting access and re-scanning. Whole-home first scans can take tens of seconds on cold caches; progress + Cancel are shown and a cancelled scan keeps its partial tree. Settings → max entries (default 1M) also caps pathological trees.

## Why is a file not offered for delete/archive in the Analyzer?

Hard protections win over every delete/archive hint. Kept/protected: system paths, files inside `.app` bundles, toolchain/Python-package directories, and anything currently open (checked with `lsof`). Every row shows its reasons — open the row before assuming a bug.

## Symlinks and hidden files

Scanning never follows symlinks unless enabled in Settings (loop-guarded by ancestor canonical paths). Hidden files are dimmed in the treemap and eviction of the Show-hidden toggle changes what is listed; settings persist to `~/.filemap/settings.json`.

## Zero-size files in the treemap

Directory sizes are the sum of children; zero-size files have no treemap area but still appear in Files/Largest.

## Windows: no chmod or hidden checkboxes

By design on Windows the Unix chmod/hidden-flag editor is replaced by an explanation — ACLs live in Explorer Properties → Security.

## macOS first launch and distribution

See the README's "Publishing on macOS (first-use checklist)": cover Gatekeeper first-launch behavior for downloaded builds, Full Disk Access, and why the App Store sandbox is incompatible with scanning arbitrary paths (distribute directly via DMG/zip). Trash moves use rename with cross-volume copy+remove fallback, and permanent delete always asks first — deleting `/` is refused.

Back to [[Home]].
