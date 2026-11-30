# 0019. The simulator moves into its own OS process

Status: Proposed

## Context

The simulator and the frontend run in one process and share the GIL. The
frontend's one coarse call per frame
([ADR 0007](0007-system-is-the-only-python-api.md)) already keeps the two
apart. Three things motivate a harder split
([#32](https://github.com/ricky-groenewald/py6502/issues/32)):

- The NES PPU at about 5.37 MHz is where a single-process frame tick starts
  to hurt.
- A slow frontend frame starves the simulator, and a frontend crash takes
  the simulator's state with it.
- Anything that speaks the protocol could drive the simulator: a headless
  run, a CLI, a later web build.

## Decision

Proposed in [#32](https://github.com/ricky-groenewald/py6502/issues/32) and
listed in the v0.2 scope of [ROADMAP.md](../ROADMAP.md):

- The simulator runs in its own OS process, behind the same `System` API.
- Framebuffers live in `multiprocessing.shared_memory`. The simulator writes
  one buffer while the frontend reads the other, and they swap by flipping
  an index. The audio ring buffer uses the same model.
- A small message protocol carries register reads, input events, debugger
  pokes and lifecycle events.
- It comes after the master clock work
  ([ADR 0016](0016-master-clock-and-processing-units.md)), so that the clock
  shape is stable before it crosses a process boundary.

The simulation itself stays single-threaded.

## Consequences

- Swapping the frontend library becomes cheap, because the frontend is then
  a thin consumer of shared memory
  ([ADR 0020](0020-frontend-library.md)).
- The framebuffer contract
  ([ADR 0013](0013-sim-owned-framebuffer.md)) changes from one buffer to
  two.
- Still to confirm with the owner: whether this belongs in v0.2 at all. It
  is in the v0.2 milestone but is not among the prerequisites of the NES
  umbrella issue
  ([#12](https://github.com/ricky-groenewald/py6502/issues/12)).
