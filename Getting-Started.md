# Getting started

## Install

Prebuilt assets are attached to each [GitHub Release](https://github.com/AiGigsme/filemap/releases) (tag-driven workflow: DMG + Linux tarball + Windows zip + checksums):

- **macOS:** open `FileMap-macOS.dmg`, drag `FileMap.app` to Applications. See the README's publishing/first-use notes for first-launch guidance.
- **Linux:** extract `filemap-linux-x86_64.tar.gz`, run `./filemap` (needs GTK/Wayland or X11 runtime libs). Desktop entry + icon included.
- **Windows:** extract `filemap-windows-x86_64.zip`, run `filemap.exe`.
- **From source:** `cargo build --release` (Rust ≥1.85), binary in `target/release/`.

## Run

```bash
cargo run --release -- /          # scan whole disk at startup (can take a while)
cargo run --release -- ~/Downloads
cargo run                         # welcome screen, pick a drive
./target/release/filemap --self-test-scan ~/Downloads 3   # headless summary
./target/release/filemap --help
```

Settings (show hidden, include hidden/symlink-following at scan time, size metric, max depth, minimum displayed size) persist automatically to `~/.filemap/settings.json`.

Toolbar: scan path + Browse, one-click volume buttons (`/`, `$HOME`, `/Volumes/*`), Show-hidden toggle, apparent vs on-disk (blocks) size, breadcrumb navigation, min-size/type filters (Settings), live progress and cancel. Scan warnings (e.g. permission-denied) are listed, not fatal.
