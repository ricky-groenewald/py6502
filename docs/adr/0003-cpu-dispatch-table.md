# 0003. The CPU dispatches through a precomputed function-pointer table

Status: Decided

## Context

Decoding an opcode is the most frequent decision in the simulator. A chain
of comparisons, or any Python-level dispatch, would sit on the hottest path
([ADR 0001](0001-cython-hot-path.md)). The 6502 also has several opcode
sets: the legal set, decimal-mode variants of ADC and SBC, the undocumented
NMOS opcodes, and later the 65C02.

## Decision

`MOS6502` holds `instruction_func[256][2] _instructions`, a table of C
function pointers built once at construction. Each opcode has two entries:
the addressing-mode function and the operation function. The clock step
reads the opcode, indexes the table and calls both.

Opcode sets are table fills, not branches:

- `set_bcd_opcodes` and `clear_bcd_opcodes` swap the ADC and SBC cells when
  the decimal flag changes.
- `set_illegal_opcodes` overlays the undocumented NMOS set
  ([PR #78](https://github.com/ricky-groenewald/py6502/pull/78)). Leaving
  that mode rebuilds the legal-only table.
- 65C02 opcodes, planned for v0.3, will be more table entries.

## Consequences

- Decode costs one indexed load per instruction.
- Adding an opcode set never touches the dispatcher.
- A mode switch rewrites cells, so switches must compose. The invalid-opcode
  mode switch re-applies the decimal cells afterwards when the D flag is
  set.
- The table is the most scrutinised data structure in the repo. A change to
  it needs the conformance suites and before and after throughput numbers.
- New decoders (PPU, mappers) follow the same pattern: build the table once
  and index it at run time.
