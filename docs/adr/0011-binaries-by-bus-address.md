# 0011. Binaries load by absolute bus address from a top-level list

Status: Decided

## Context

The first config format attached a binary to one memory region, through a
`source` field and a `load_offset`. That could not describe a payload that
spans two adjacent regions. It made the UI offer a file picker per region,
which is not how people think about loading a ROM. It also left the bundled
binary picker with nowhere clean to attach.

## Decision

Binaries are a top-level `binaries:` list. Each entry has a `source` URI, an
absolute `address` and an optional `bus`
([PR #56](https://github.com/ricky-groenewald/py6502/pull/56)).

- A binary may span several contiguous regions. The loader slices it across
  them.
- A binary may target a `read_only` region. The initial payload is written
  straight into the memory buffer, and the read-only guard applies only to
  writes through the bus at run time.
- Validation Rule 13 requires the range to be fully mapped, with no gaps and
  no overlap between binaries.
- `source` and `load_offset` were removed from memory regions with no
  compatibility shim, because the format had not shipped yet.

At run time, `System.load_binary_at(address, data)` follows the same model.

## Consequences

- The config says what the hardware manual says: "this ROM goes at `$FF00`".
- An old file with `memory[].source` fails as an unknown field.
- Rule 11, the old per-region size check, is reserved so that the rule
  numbers in error messages stay stable.
- Memory regions are always zero-initialised. Preloading is only done
  through `binaries:`.
