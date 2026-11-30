# 0012. GPL test binaries are fetched at run time and never bundled

Status: Decided

## Context

The simulator passes the Klaus Dormann functional test and the Bruce Clark
decimal test. The binaries come from
[amb5l/6502_65C02_functional_tests](https://github.com/amb5l/6502_65C02_functional_tests),
which is GPL-3.0. The original plan was to ship them as simulator assets and
run them from pytest.

Two problems came up
([PR #54](https://github.com/ricky-groenewald/py6502/pull/54),
[#50](https://github.com/ricky-groenewald/py6502/issues/50)). Bundling
GPL-3.0 binaries into a package with a non-commercial license
([ADR 0014](0014-polyform-noncommercial-license.md)) is a distribution
problem the project should not take on. And a test ROM in the binary picker
is not a feature anyone needs.

## Decision

GPL-3.0 and license-unclear test binaries never enter the repository or the
distribution. Thin runner scripts under `scripts/` fetch them at run time,
pinned to an upstream commit. CI runs the same command a contributor runs
locally. The same rule covers nestest
([#73](https://github.com/ricky-groenewald/py6502/issues/73)) and the other
NES test ROMs
([#4](https://github.com/ricky-groenewald/py6502/issues/4)).

## Consequences

- No GPL bytes are distributed with py6502.
- The runners are not written yet
  ([#50](https://github.com/ricky-groenewald/py6502/issues/50), v0.2). Until
  then the suites run by hand from scripts that are not committed.
- Conformance runs need network access, or a cached copy.
- Measuring throughput the [PERFORMANCE.md](../PERFORMANCE.md) way means
  fetching the Klaus binary yourself.
