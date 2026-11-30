# 0016. System holds a master clock and steps processing units by integer dividers

Status: Proposed

The docs describe this shape as settled, and nothing of it is built yet. The
owner asked on 2026-11-30 to go over it once more before it is built.

## Context

v0.1 has one bus and one clocked chip. The cycle loop lives in
`BusController`, which also owns the CPU reference.

The NES has two clocked chips. On NTSC the CPU runs at master/12 and the PPU
at master/4, so the PPU ticks three times per CPU cycle. On PAL the dividers
are 16 and 5, a ratio of 3.2 to 1 that is not a whole number. A loop that
lives on one bus cannot step two chips in lockstep.

## Decision

As described in [ARCHITECTURE.md §4](../ARCHITECTURE.md#4-clocking) and
[#27](https://github.com/ricky-groenewald/py6502/issues/27):

- The cycle loop moves from `BusController` into `System`
  ([#80](https://github.com/ricky-groenewald/py6502/issues/80)). The bus
  becomes a pure address router.
- A `ProcessingUnit` base class (`tick()`, `reset()`, `bind()`) sits above
  `MOS6502` and the PPU. `System` keeps a typed CPU slot and calls the
  inlined CPU step for it. Other units live in a fixed-size C array with
  their dividers.
- The loop iterates the fastest unit, not the master clock. Slower units
  fire from integer accumulators. NTSC: the CPU steps every third PPU dot.
  PAL: add 5 per dot and step the CPU when the total reaches 16.
- A system with one unit, such as the Apple I, keeps a dedicated loop that
  is bit-identical to today's.
- Tick hooks ([ADR 0006](0006-system-owns-the-clock.md)) move to `System`,
  keyed by clock domain. The default is the CPU domain.
- The config gains `master_hz` and a `processors` list with a divider per
  unit, as schema version 2
  ([#82](https://github.com/ricky-groenewald/py6502/issues/82)). Version 1
  files keep loading.
- The external API does not change. `run_for_microseconds` stays the single
  coarse entry point.

## Consequences

- The Apple I must stay bit-identical, with throughput inside the noise of
  the v0.1 baseline.
- The PAL ratio is handled with integers. No fractional clock is needed.
- `step_cycle` keeps meaning one CPU cycle.
- The R2A03, the PPU bus, the PPU register window and PAL support all build
  on this (#66, #68, #70, #74).
- The name `processors` is a working name
  ([#82](https://github.com/ricky-groenewald/py6502/issues/82)).
- ARCHITECTURE §3, §4 and §6 are rewritten when it lands.
