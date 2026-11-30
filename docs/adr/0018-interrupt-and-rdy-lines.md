# 0018. CPU interrupts and RDY are modelled as lines, not calls

Status: Proposed

The issues describe this shape in detail, and nothing of it is built yet.
The owner asked on 2026-11-30 to go over it once more before it is built.

## Context

`MOS6502.send_irq()` and `send_nmi()` exist, but nothing calls them and they
act immediately. Real hardware has lines. IRQ is level-triggered and shared
by every source. NMI is edge-triggered. The CPU samples both at a fixed
point in each instruction. RDY halts the CPU on a read cycle.

The NES has three IRQ sources (APU frame counter, DMC, MMC3), one NMI source
(the PPU), and a DMA unit that halts the CPU through RDY.

## Decision

As described in
[#84](https://github.com/ricky-groenewald/py6502/issues/84) and
[#67](https://github.com/ricky-groenewald/py6502/issues/67):

- `set_irq(source_bit, level)`: each source owns one bit. IRQ is pending
  while any bit is set and the I flag is clear.
- `set_nmi(level)`: the CPU detects the edge. A level that stays high does
  not trigger again.
- Both are sampled where the hardware samples them, including the NMOS quirk
  that a taken branch without a page cross delays the interrupt by one
  instruction.
- `set_rdy(level)`: sampled every cycle. While it is low and the cycle is a
  read, the CPU repeats that read with its state frozen. A write completes
  first.
- The old `send_irq` and `send_nmi` are removed or rerouted, so there is one
  path.
- Devices drive levels. The CPU owns the timing. "Model the lines, not the
  quirks."

## Consequences

- NES behaviours such as NMI suppression on a `$2002` read, and re-arming
  NMI through `$2000`, fall out of the line model without code for each
  case. The blargg tests are the proof.
- The Apple I never drives these lines, so its hot path does not change.
- The R2A03 DMA engine is the first user of RDY
  ([#66](https://github.com/ricky-groenewald/py6502/issues/66)). C64 bad
  lines and the Atari 2600 `WSYNC` are the same mechanism later.
- The master loop ([ADR 0016](0016-master-clock-and-processing-units.md))
  calls no interrupt code. Units set the lines on the CPU directly.
- The sampling rule is written down in the CPU note
  ([#86](https://github.com/ricky-groenewald/py6502/issues/86)).
