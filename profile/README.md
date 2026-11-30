# Machine198x

Machine facts that more than one tool needs, written once.

Some machines have more than one CPU, and each CPU can see the same memory at a
different address. On the Sega Mega Drive, the Z80's RAM at `$0000`–`$1FFF` is
at `$A00000`–`$A01FFF` to the 68000. An assembler needs that table to share
labels between the two programs. A debugger needs it to show the Z80's symbols
while stopped on the 68000.

`machine198x` holds that table for each machine. Every fact cites a primary
source, such as a manual, datasheet or service guide. The crate has no
dependencies, so any tool can use it.

**Status:** set up, not yet built.

## Repositories

- **[machine198x](https://github.com/machine198x/machine198x)** — the
  `machine198x` crate.

## Part of the 198x family

Read by [Asm198x](https://github.com/asm198x) and
[Emu198x](https://github.com/emu198x). It is a project of its own because both
tools read the same facts, and neither should keep the master copy.

## Foundations

Every project in the 198x family shares three documents: [why it exists](https://github.com/machine198x/.github/blob/main/MANIFESTO.md), [the principles it decides by](https://github.com/machine198x/.github/blob/main/PRINCIPLES.md), and [how it works on a subject](https://github.com/machine198x/.github/blob/main/PRACTICE.md).
