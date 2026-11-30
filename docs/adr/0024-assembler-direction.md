# 0024. The assembler direction for v0.3

Status: Open

## Context

py6502 once had its own assembler, `py6502asm`. It was removed in October
2025: "although a fun exercise, [it] has loads of bugs and it doesn't seem
worth the effort to create my own"
([#28](https://github.com/ricky-groenewald/py6502/issues/28)). That issue
says cc65 will be included in a future update.

The v0.3 milestone is about development tools: an assembler, an editor for
code snippets, and a character-map and sprite editor.

## Decision

Not made. The sources disagree:

- [#19](https://github.com/ricky-groenewald/py6502/issues/19) lists two
  options: finish an own assembler with a disassembler and no outside
  dependency, or use [cc65](https://github.com/cc65/cc65) as a submodule or
  vendored copy. It prefers cc65.
- [ROADMAP.md](../ROADMAP.md) describes "a real in-process assembler" whose
  replacement "will be built against the `System` API".

## Consequences

Until this is decided:

- The v0.3 editor and snippet work
  ([#24](https://github.com/ricky-groenewald/py6502/issues/24)) has no
  assembler to target.
- The debug panel's disassembly keeps its own opcode tables in
  `ui/utils/instructionmaps.py`.

If cc65 is chosen, its license and the way it is shipped need checking
against [ADR 0012](0012-gpl-test-binaries-fetched-at-run-time.md) and
[ADR 0014](0014-polyform-noncommercial-license.md) before it is bundled.
