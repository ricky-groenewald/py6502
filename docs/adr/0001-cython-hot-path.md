# 0001. The simulator hot path is Cython, and no Python runs per cycle

Status: Decided

## Context

The simulator advances one CPU clock cycle at a time. An Apple I at 1 MHz
needs about 16,667 cycles per 60 Hz frame, and the NES PPU planned for v0.2
runs at about 5.37 MHz. A Python-level call per cycle cannot keep up with
that.

The project started in pure Python in January 2024. `Component`, `Memory`
and the bus controller were rewritten in Cython in March 2024 (commits
`f2fa866`, `b38f6b1`), and the CPU followed in January 2025 (`e3b02f4`).
The repo holds no measurements from that time.

## Decision

Everything on the clock path is Cython `cdef` code under `src/py6502/sim/`.
Each `.pyx` has a matching `.pxd`. No Python loop runs in steady state: if
code runs once per cycle, or once per frame for every pixel, it is compiled.
The frontend under `src/py6502/ui/` stays pure Python.

The detailed rules are in
[`src/py6502/sim/CLAUDE.md`](../../src/py6502/sim/CLAUDE.md). "No Python
loops in steady state" outranks the others.

## Consequences

- Any change to a `.pyx` or `.pxd` needs a rebuild (`pip install -e .`), and
  every new module needs an entry in `setup.py`.
- The build uses `-O3 -march=native -flto`, so it is tuned for the host CPU
  and is rebuilt when moving machines.
- The v0.1 baseline is about 220 million cycles per second on the Klaus
  Dormann functional test (see [PERFORMANCE.md](../PERFORMANCE.md)).
- Python tests cannot reach `cdef` internals. They go through the
  Python-visible API ([ADR 0007](0007-system-is-the-only-python-api.md)).
- The rule is enforced by a test, not only by review
  ([ADR 0015](0015-structure-test-and-recorded-baselines.md)).
