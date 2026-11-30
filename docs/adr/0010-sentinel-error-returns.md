# 0010. Bus reads and writes report errors with a -1 sentinel

Status: Decided

## Context

The crash modes ([ADR 0008](0008-invalid-opcode-and-unmapped-memory-modes.md))
need exceptions to travel from a component, through the bus and the CPU, up
to the frontend. The first version declared the per-cycle call chain as
`cdef void ... except *`. Cython then checks `PyErr_Occurred()` after every
call. Throughput on the Klaus Dormann test fell from about 80 MHz to about
64 MHz, and profiling showed about 49% of CPU time in that check
([#38](https://github.com/ricky-groenewald/py6502/issues/38)).

A first attempt with mechanical fixes (declarations, retyping, bounds-check
flags) recovered nothing.

## Decision

The whole per-cycle call chain returns `int` with `-1` reserved as the error
sentinel (`except -1`): `Component.read` and `write` and every subclass, the
CPU clock step, every addressing-mode function and every opcode function.
The happy-path value of a read or write is the byte, 0 to 255. `write`
returns the data written.

The CPU step is also inlined into the cycle loop through a `cdef inline`
helper whose body lives in `mos6502.pxd`.

Both changes landed in
[PR #48](https://github.com/ricky-groenewald/py6502/pull/48), which measured
64 MHz before and 224 MHz after on the same machine.

## Consequences

- Error propagation costs one integer compare per call.
- Every `Component` subclass must use the exact signatures
  `cdef int read(...) except -1` and `cdef int write(...) except -1`.
- A component must never return `-1` on purpose.
- `except *` does not belong on the hot path.
