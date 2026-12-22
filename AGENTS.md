# Machine198x — org container

> Read [`PRINCIPLES.md`](.github/PRINCIPLES.md) first. [`MANIFESTO.md`](.github/MANIFESTO.md) is why the project exists.

This folder is the org container for the **`machine198x` GitHub organisation**. It is not a Git repo; each child folder is an independent repo with its own remote. Commit inside the repo that owns the file.

Machine198x holds per-machine facts that more than one family tool reads. It covers memory timing now; how each CPU in a multi-CPU machine sees shared memory comes next. On the Mega Drive, Z80 `$0000`–`$1FFF` is 68000 `$A00000`–`$A01FFF`. Asm198x will read that table to share symbols between CPUs, and Emu198x to show the right symbols in the debugger. See the 198x family's shared project context (private; not part of this repository) and the binding decision, the 198x family's decision *Machine memory views get a neutral home: Machine198x* (private; not part of this repository).

**Status:** building. The crate has memory timing for the TI-99/4A, the Intellivision and the Amiga 500, and is on crates.io. Memory views start after Asm198x records which CPU each section runs on ([asm198x#948](https://github.com/asm198x/asm198x/issues/948)).

## Layout

- [`machine198x/`](machine198x/) — the `machine198x` crate.
- `.github/` — this repo: org profile, community-health files, and the three shared foundation documents.

## The constraints to protect

- **Authored, not extracted.** Every fact cites a published source by name (title, publisher or author, year, page or section), held in the project's private reference library, which is never cited by path. The project's own syntheses are working notes, not a source to cite. Emulator code is something to check against this crate, never a source for it.
- **Zero dependencies.** The data is const Rust, so Asm198x and Emu198x can both depend on it without taking on anything else.
- **Grow only on demand.** A new kind of machine fact comes in when a consumer needs it, not because it would fit here.
