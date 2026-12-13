# Building and releases

```bash
cargo build --release   # Rust ≥1.85, binary in target/release/
cargo test              # see the README "Test" section
```

- macOS packaging: `./scripts/package-macos.sh` builds `dist/FileMap.app` + `dist/FileMap.dmg`. The README's "Publishing on macOS (first-use checklist)" covers Gatekeeper/signing, why the App Store sandbox is incompatible, and Full Disk Access — read it before distributing a build.
- CI: cross-platform (`.github/workflows/filemap.yml`: macOS/Linux/Windows build + tests + headless smoke).
- Releases: tag-driven workflow publishes macOS DMG, Linux tarball, Windows zip and checksums on the [Releases page](https://github.com/AiGigsme/filemap/releases).

Back to [[Home]].
