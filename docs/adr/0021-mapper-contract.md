# 0021. The mapper contract

Status: Open

## Context

An NES cartridge mapper decides four things at run time: the CPU-side
mapping of `$8000-$FFFF` (and optional RAM at `$6000-$7FFF`), the PPU-side
mapping of `$0000-$1FFF`, the nametable mirror mode, and for some mappers an
IRQ line.

The bus table is static, with one owner per address
([ADR 0004](0004-flat-bus-address-table.md)). Bank switching has to work
with or around that.
[#71](https://github.com/ricky-groenewald/py6502/issues/71) is a design-only
issue that exists to settle the contract before any mapper code is written.

## Decision

Not made. #71 recommends a proxy: the mapper is one `Component` over a large
address range and does a second lookup into its own bank table. The table
stays static, and a bank switch is one field update. The alternative is
rewriting the bus table on every bank switch.

Still to settle, from #71:

- Proxy or table rewrite.
- How the mapper's outputs (CPU banks, PPU banks, mirror mode, IRQ line) are
  observed by the PPU bus, the nametables and the CPU.
- How a mapper observes PPU bus activity it does not own, such as the A12
  edges MMC3 counts: a tick hook on PPU reads, or an edge signal from the
  PPU bus.
- How mappers register, and how the iNES loader finds one by mapper index.

## Consequences

Until this is decided:

- Cartridge loading is blocked
  ([#13](https://github.com/ricky-groenewald/py6502/issues/13)).
- The mirror-mode input of the PPU bus
  ([#68](https://github.com/ricky-groenewald/py6502/issues/68)) and the
  mapper IRQ source
  ([#67](https://github.com/ricky-groenewald/py6502/issues/67)) have no
  fixed shape.

The proxy costs one extra array lookup and one `cdef` call per access on top
of the base bus dispatch.
