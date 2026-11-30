# 0002. Emulation is cycle-accurate, and hardware timing is a contract

Status: Decided

## Context

py6502 aims to emulate real 6502-era machines, and software for those
machines depends on timing. Wozmon polls the Apple I display's busy bit. On
the NES, a dummy read that lands on a PPU or APU register changes what a
game does
([#77](https://github.com/ricky-groenewald/py6502/issues/77)).

The first tracked issue was a cycle-accuracy check of the CPU
([#1](https://github.com/ricky-groenewald/py6502/issues/1)), and a later
one brought the Apple I closer to the real machine
([#31](https://github.com/ricky-groenewald/py6502/issues/31)).

## Decision

- The CPU core advances one clock cycle per step, not one instruction.
- Timing that the emulated software can observe is derived from the
  hardware and locked by a test. `Apple1Display` holds its busy bit for one
  NTSC frame, computed as `round(cpu_hz / 60)` cycles, and
  `test_dsp_busy_timing_via_system_run_cycles` pins it.
- Real chip boundaries are kept. The Apple I PIA is two components on the
  bus, display and keyboard, matching the real 6821.
- Hardware behaviour is modelled, not its visible effects. The v0.2 issues
  follow this: "Cycle-exact from the start. No synchronous DMA shortcut"
  ([#66](https://github.com/ricky-groenewald/py6502/issues/66)) and "Model
  the lines, not the quirks"
  ([#67](https://github.com/ricky-groenewald/py6502/issues/67)).

## Consequences

- Instruction-stepped shortcuts and fixed cycle constants are ruled out,
  which costs more work per feature.
- A change to `cpu/mos6502.pyx` needs the Klaus Dormann and Bruce Clark
  suites green.
- A new peripheral with observable timing gets its timing test first.
- A known gap remains: the dummy-read addresses of indexed addressing modes
  are not yet audited
  ([#77](https://github.com/ricky-groenewald/py6502/issues/77)).
