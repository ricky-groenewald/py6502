# 0007. System is the simulator's only Python API, called once per UI frame

Status: Decided

## Context

Several simulator classes used to expose `cpdef` and `def` methods, and the
frontend reached into them (for example
`system.inputs[0].add_character_to_kb_buffer()`). Every such method invites
a Python loop around it, and ties the frontend to the simulator's
internals.

## Decision

Only `System` exposes methods to Python. Every other simulator class is
`cdef`-only
([PR #39](https://github.com/ricky-groenewald/py6502/pull/39), closing
[#37](https://github.com/ricky-groenewald/py6502/issues/37)). Display and
input devices are reached through virtual hooks on `Component`
(`get_framebuffer`, `send_input`, `clear_input`) that `System` calls.

The frontend makes one coarse call per UI frame, `run_for_microseconds` or
`run_cycles`, followed by cheap reads such as `get_registers`. Debug
stepping from button callbacks is the one exception.

If the frontend needs something `System` does not offer, it is added to
`System`. Nothing reaches around it.

## Consequences

- A frame's cost in Python does not grow with the number of cycles.
- Tests also go through `System`. A test that needs something hidden is a
  reason to talk about the API, not to add a back door.
- The `System` API grows with the debug features (`peek`, `poke`,
  `is_mapped`, `send_key`, and so on), and each addition is documented in
  [ARCHITECTURE.md](../ARCHITECTURE.md).
- The config dataclasses, loader and writer in `py6502.sim.system` are also
  public. They are plain Python and are not on the clock path.
- The narrow boundary is what would let the simulator move behind a process
  boundary ([ADR 0019](0019-simulator-in-its-own-process.md)).
