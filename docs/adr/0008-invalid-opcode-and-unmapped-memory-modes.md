# 0008. Invalid opcodes and unmapped memory have modes chosen at run time

Status: Decided

## Context

The simulator used to crash, or silently swallow the exception, on an
invalid opcode or an access to unmapped memory
([#25](https://github.com/ricky-groenewald/py6502/issues/25)). Real hardware
has defined behaviour for both. Someone debugging their own program wants
the opposite: to be stopped at the first bad access.

## Decision

Both behaviours are modes, set on `System` at run time.

Unmapped memory (`set_unmapped_memory_mode`):

- **Open bus** (default): a read returns the last value on the data bus, and
  a write is dropped. This matches the hardware.
- **Crash**: the access raises `UnallocatedAddressError`.

Invalid opcodes (`set_invalid_opcode_mode`):

- **0, NOP**: the opcode runs as a 2-cycle implied NOP.
- **1, Crash** (default): the CPU raises `InvalidOPCode`.
- **2, Illegal opcodes**: the undocumented NMOS set is simulated
  ([PR #78](https://github.com/ricky-groenewald/py6502/pull/78)).

An error reaches the frontend, which pauses the simulator. The first two
opcode modes and both memory modes came in
[PR #36](https://github.com/ricky-groenewald/py6502/pull/36).

## Consequences

- No mode adds a branch to the hot path. Open-bus reads go through a pointer
  to the bus's data value, and an opcode mode switch rewrites the dispatch
  table ([ADR 0003](0003-cpu-dispatch-table.md)).
- The two defaults differ on purpose: memory behaves like the hardware,
  opcodes stop on error.
- Mode 2 can be set from Python but not yet from the app
  ([#85](https://github.com/ricky-groenewald/py6502/issues/85)).
- A debug `peek` currently changes the value the next open-bus read returns
  ([#62](https://github.com/ricky-groenewald/py6502/issues/62)).
