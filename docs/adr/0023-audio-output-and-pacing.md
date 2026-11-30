# 0023. How audio gets out, and what paces the emulator once sound exists

Status: Open

## Context

v0.1 has no audio. The NES APU is planned for v0.2
([#18](https://github.com/ricky-groenewald/py6502/issues/18)). DearPyGui has
no audio output. The simulator is single-threaded and is paced by the wall
clock, once per UI frame ([ADR 0009](0009-wall-clock-pacing.md)).
[ARCHITECTURE.md §9](../ARCHITECTURE.md#9-whats-deliberately-not-here) says
audio "may introduce a producer/consumer ring buffer but will not introduce
multithreaded simulation".

## Decision

Not made. #18 leaves these open:

- **Synthesis.** Mix at CPU rate and decimate through a low-pass filter, or
  band-limited synthesis (amplitude deltas at CPU-cycle timestamps, mixed at
  the output rate). #18 notes the second is cheaper and alias-free.
- **Sink.** "sounddevice (or equivalent)".
- **Threading.** #18 sketches a single-producer, single-consumer ring with
  no locks, read from an audio callback. The callback needs the GIL, and the
  simulator holds it for a whole batch.
- **Pacing.** Nothing says whether the wall clock, the audio device or
  vsync leads once sound exists.

## Consequences

Until this is decided:

- The APU's channel logic can be built, but its output stage cannot.
- The ring's depth is unknown. It must be deeper than the longest simulator
  batch, and #18 hands dropouts under UI stalls to the process split
  ([ADR 0019](0019-simulator-in-its-own-process.md)).
- The choice of sink interacts with the choice of frontend library
  ([ADR 0020](0020-frontend-library.md)).
