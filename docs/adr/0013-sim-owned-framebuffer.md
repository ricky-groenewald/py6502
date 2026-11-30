# 0013. The simulator owns the framebuffer, and the frontend binds it once

Status: Decided

## Context

`TextDisplay` used to build a fresh Python list of about 245,760 floats
every frame, and DearPyGui copied it again into a dynamic texture. That was
a Python loop and two allocations per frame, against the hot-path rules
([ADR 0001](0001-cython-hot-path.md)). On the development machine the
Apple I preset used about 85% of one core.

## Decision

A display component owns one preallocated RGBA float buffer and never
reassigns it
([PR #76](https://github.com/ricky-groenewald/py6502/pull/76)).

- `get_framebuffer()` is a pure getter that returns that buffer.
- `render_framebuffer()` refreshes it in compiled code, once per UI frame.
- `System.sync_display()` is the one place that calls the render. It runs at
  the end of `run_for_microseconds`, `step_cycle` and `step_instruction`.
  The low-level `run_cycles` skips it.
- The frontend binds a DearPyGui raw texture to the buffer once, when a
  system loads. Nothing is pushed from Python per frame.

Render and getter are split on purpose. With the render inside the getter,
the frontend would have to call the getter every frame only for its side
effect.

## Consequences

- The same workload dropped to about 10% of one core.
- A display must never replace its buffer object, or the texture would keep
  reading the old one.
- `PixelDisplay`, planned for the NES, follows the same contract
  ([#69](https://github.com/ricky-groenewald/py6502/issues/69)).
- The frontend library must be able to read a buffer in place. That matters
  for the choice in [ADR 0020](0020-frontend-library.md).
- Whether float RGBA stays the format for the PPU is not decided
  ([ADR 0022](0022-ppu-display-contract.md)).
