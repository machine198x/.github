# Contributing to Machine198x

Thanks for taking a look. Machine198x holds machine facts that more than one
198x tool reads, starting with how each CPU in a multi-CPU machine sees shared
memory.

This file applies to every repo in the [machine198x](https://github.com/machine198x)
org.

## Cite every fact

Each address range, mirror or window names its source: a manual, datasheet,
service guide or magazine, ideally from the family's `reference/` library. An
emulator's code is not a source. Emu198x is checked against this crate, so
copying from it would make that check pass without proving anything.

## A change reaches two other projects

Asm198x and Emu198x both read this crate. Before changing a published fact or
type, say what each of them sees after the change, and whether either needs to
change first.

## Keep it dependency-free

The data is const Rust with no dependencies. A change that adds one is the change
to argue about.

## Before opening a pull request

Run `cargo test`, `cargo clippy` and `cargo fmt --check`.
