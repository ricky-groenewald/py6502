# 0009. The simulator is paced by wall-clock time, with a cap on catch-up

Status: Decided

## Context

The frame loop used to run a fixed 16,667 microseconds of simulation per UI
frame, assuming 60 frames a second. DearPyGui renders at the display's
refresh rate, so a 120 Hz monitor ran the Apple I at 2 MHz and a 30 Hz
display ran it at 500 kHz
([#45](https://github.com/ricky-groenewald/py6502/issues/45)).

## Decision

Each UI frame, the frontend measures the wall-clock time since the previous
frame, clamps it to `MAX_CATCH_UP_SECONDS` (0.05 s), and passes it to
`System.run_for_microseconds`
([PR #47](https://github.com/ricky-groenewald/py6502/pull/47)).

Two alternatives were set aside in that pull request. `time.sleep()` has low
resolution and stalls rendering. A deficit accumulator is not needed,
because the 6502 can resume from any whole-cycle boundary and nothing
requires a fixed timestep.

## Consequences

- The emulated clock stays at the configured `cpu_hz` whatever the
  display's refresh rate.
- An open dialog or a long pause does not cause a fast-forward burst
  afterwards. The simulator drops that time instead.
- The order inside a frame is fixed: drain input, run the simulator,
  present.
- Pacing is a frontend matter. The simulator's clocking model does not know
  about wall-clock time.
- Once audio exists, whether the wall clock or the audio device leads is not
  decided ([ADR 0023](0023-audio-output-and-pacing.md)).
