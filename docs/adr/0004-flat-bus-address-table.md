# 0004. The bus routes through a flat per-address table

Status: Decided

## Context

Every CPU cycle reads or writes the bus. Finding the component that owns an
address by walking a list, or by a dictionary lookup, would cost more than
the access itself ([ADR 0001](0001-cython-hot-path.md)).

## Decision

`BusController` holds `MappedAddress _component_address_map[0x10000]`. Each
entry carries a borrowed `PyObject*` to the owning `Component` and that
component's internal offset. A read is one table index, one cast and one
`cdef` virtual call.

- Unmapped addresses point at a shared `EmptyAddress` sentinel
  ([ADR 0008](0008-invalid-opcode-and-unmapped-memory-modes.md)).
- `add_component` checks that the range fits and overlaps nothing, fills the
  slots and keeps the reference counts right.
- Mirroring, banking and bus splits are not the bus controller's job. They
  belong to the orchestrator and to components.

## Consequences

- No hash lookup and no Python attribute access on a bus access. Bounds
  checks are off because the address is already 16 bits.
- Each bus costs 65,536 entries whatever its width. The v0.2 plan keeps the
  static table and adds an address mask for narrower buses
  ([#81](https://github.com/ricky-groenewald/py6502/issues/81)).
- Two components cannot share an address range. A window with several
  owners needs one proxy component that dispatches by offset
  ([#90](https://github.com/ricky-groenewald/py6502/issues/90)).
- Whether bank switching rewrites the table or goes through a proxy is not
  decided ([ADR 0021](0021-mapper-contract.md)).
