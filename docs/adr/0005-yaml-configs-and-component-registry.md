# 0005. Machines are pure-data YAML configs, resolved through a component registry

Status: Decided

## Context

Until April 2026 the Apple I was wired up by hand in code. The roadmap
wants many machines (Apple I, NES, later the C64 and others), and wants
users to describe and share their own. A machine description that is code
cannot be shared safely.
[PR #35](https://github.com/ricky-groenewald/py6502/pull/35) replaced the
hand-wired setup with a declarative one.

## Decision

- A machine is a YAML file: CPU, memory regions, display, inputs, audio,
  other components, buses and binaries. It never contains code.
- Component types are named by string and resolved through
  `COMPONENT_REGISTRY` in `src/py6502/sim/system/registry.py`. A class is
  registered there explicitly. Importing a module registers nothing.
- ROM data lives in external files, referenced by `resource:` or `file:`
  URIs. There is no network scheme.
- Validation is strict, with numbered rules. Unknown fields fail the load.
- The loader produces frozen dataclasses (`SystemConfig` and its parts).
  `System` is built from those.
- The sections are typed for the author (`display`, `inputs`, `audio`,
  `other`), and `System` treats their contents as components alike.
- Every file carries a schema `version`.

The full contract is [SYSTEM_CONFIG.md](../SYSTEM_CONFIG.md).

## Consequences

- Sharing a config never shares executable code, and a config cannot
  instantiate a type py6502 has not registered.
- A new machine arrives as a preset YAML plus new components, not as a
  `System` subclass. The frontend reads the same format and hard-codes no
  machine.
- A new component is unreachable until it is added to the registry.
- A typo in a field name is an error, not a silent default.
- Schema changes that break old files need a new version number and a way to
  keep old files loading
  ([ADR 0016](0016-master-clock-and-processing-units.md)).
