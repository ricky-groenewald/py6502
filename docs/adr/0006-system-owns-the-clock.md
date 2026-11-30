# 0006. System owns the clock, and peripherals get one tick-hook call per batch

Status: Decided

## Context

Before April 2026 the Apple I class ran its own loop of 16,667 cycles per
frame. A peripheral that drives the clock makes every new machine a special
case, and puts a loop where the performance rules cannot be checked in one
place. Some peripherals still need cycle-level timing: the Apple I display
holds its busy bit for an exact number of cycles.

## Decision

`System` is the single owner of the clock. Its entry points are
`run_cycles` and `run_for_microseconds`. Peripherals never own a clock
loop.

A component that needs timing overrides
`cdef void on_cycles_elapsed(self, unsigned long n)` and subscribes in
`bind()` through `system.register_tick_hook(self)`. The hook fires once per
`run_cycles` batch with the batch's cycle count, not once per cycle.

This landed with the `System` rewrite in
[PR #35](https://github.com/ricky-groenewald/py6502/pull/35).

## Consequences

- A hook costs one C virtual call per batch, and the CPU loop is untouched.
- Hook timing is exact at batch granularity. `Apple1Display` counts its busy
  timer down in the hook, and
  `test_dsp_busy_timing_via_system_run_cycles` pins that behaviour.
- Today the loop itself sits in `BusController.run_cycles`, called from
  `System`. The v0.2 plan moves it into `System`
  ([ADR 0016](0016-master-clock-and-processing-units.md)).
- A device that must step every cycle, such as the NES PPU, does not fit a
  batch hook. The v0.2 plan makes it a processing unit
  ([ADR 0016](0016-master-clock-and-processing-units.md)).
