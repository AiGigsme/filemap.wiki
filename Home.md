# FileMap

Visual disk & file manager in Rust. FileMap scans a hard drive or folder and **maps everything by size**: a squarified treemap where each rectangle's area is proportional to file size, colored by type, including hidden files.

Click any block to inspect the file's actual settings — permissions (`rwxrwxrwx` + octal, owner/group/other), uid:gid, hidden state (dotfile and macOS `chflags` flag), symlink target, apparent and on-disk size, and modified/created timestamps — and manage it: open, reveal, edit text in the built-in editor, rename, duplicate, copy/move, create, chmod, hidden-flag toggle, move to Trash, or delete permanently (extra confirmation; deleting `/` is refused).

## Start here

- [[Getting-Started]] — install (prebuilt releases or from source), first scan, settings
- [[Views-and-Analyzer]] — Treemap, Files, Largest, Types, Analyzer, Ollama tab, safety notes
- [[Building-and-Releases]] — building, packaging, CI, tests
- [[Troubleshooting]] — scans, permissions, first-launch and safety questions
- [[Architecture]] — how the crate is put together

Source and canonical description: https://github.com/AiGigsme/filemap (README.md)
