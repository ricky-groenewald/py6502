# 0022. The display contract for the PPU

Status: Open

## Context

Display and input behaviour is a set of optional hooks on `Component`
(`get_framebuffer`, `render_framebuffer`, `send_input`, `clear_input`).
`System` keeps one display slot. The only display so far is the Apple I's
character grid, and its buffer is RGBA floats
([ADR 0013](0013-sim-owned-framebuffer.md)). The video window's texture is
fixed at 256 by 240.

The NES needs bitmap output.
[#69](https://github.com/ricky-groenewald/py6502/issues/69) specifies a
`PixelDisplay` primitive with the same contract as `TextDisplay`: a
preallocated RGBA float buffer, refreshed once per UI frame.

## Decision

Not made. Three questions are open:

- **Base classes or hooks.**
  [#40](https://github.com/ricky-groenewald/py6502/issues/40) suggests
  `Input` and `Display` classes that extend `Component`, in place of the
  hooks on `Component` itself. It is one sentence long and predates the
  current framebuffer contract.
- **Pixel format.** Nothing says whether RGBA floats stay the format for a
  PPU that produces a full bitmap 60 times a second. #69 asks for the render
  cost to be measured and recorded.
- **One display.** `System` holds a single display, and
  [SYSTEM_CONFIG.md §12](../SYSTEM_CONFIG.md#12-future-extensions) defers a
  `displays` list. The pattern-table, background and sprite views
  (#14, #15, #16) each want a `PixelDisplay`.

## Consequences

Until this is decided:

- `PixelDisplay`
  ([#69](https://github.com/ricky-groenewald/py6502/issues/69)) can be built
  to the current contract, but the three renderer issues have no settled way
  to be shown side by side.
- #40 stays open with no design.
- The shared-memory framebuffer of
  [ADR 0019](0019-simulator-in-its-own-process.md) depends on the format
  chosen here.
