# 0017. Mirroring is a mirrors count with a derived mask

Status: Proposed

The docs describe this shape as settled, and nothing of it is built yet. The
owner asked on 2026-11-30 to go over it once more before it is built.

## Context

Real machines repeat small devices across a larger address range. The NES
has 2 KiB of RAM visible four times over `$0000-$1FFF`, and eight PPU
registers repeated 1,024 times over `$2000-$3FFF`. Its PPU bus is 14 bits
wide and repeats across the 16-bit range.

The bus table has one slot per address
([ADR 0004](0004-flat-bus-address-table.md)). The simple way to mirror is to
register the same region several times.

## Decision

As described in
[#81](https://github.com/ricky-groenewald/py6502/issues/81) and
[SYSTEM_CONFIG.md §12](../SYSTEM_CONFIG.md#12-future-extensions):

- A memory region or component spec takes an optional `mirrors` count,
  written the way hardware manuals put it: "2 KiB mirrored 4 times".
- The component is registered once over `size × mirrors` addresses. Its
  internal address is `offset & (size - 1)`, so `size` must be a power of
  two.
- The mask is derived by the loader. Nobody writes it by hand.
- `BusController` gets an `address_mask` (`0x3FFF` for the PPU bus) applied
  before the table lookup. The 64K table stays static.

Registering a region several times was set aside because MMC1 changes
mirror mode at run time, and re-registering would rewrite the address table
each time.

## Consequences

- A run-time mirror change is one field update, not a table rewrite.
- Only power-of-two repeats fit. Nametable mirroring is a bit remap, not a
  mask, so it gets its own component
  ([#68](https://github.com/ricky-groenewald/py6502/issues/68)).
- The YAML field arrives with schema version 2
  ([#82](https://github.com/ricky-groenewald/py6502/issues/82)), and the
  loader checks that `size × mirrors` fits the bus.
