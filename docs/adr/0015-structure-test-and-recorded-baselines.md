# 0015. Performance is guarded by a structure test and recorded baselines

Status: Decided

## Context

"No Python on the hot path" ([ADR 0001](0001-cython-hot-path.md)) was only a
sentence in `CLAUDE.md`. The conformance suites check correctness, so a
change could pass them while running several times slower. A timing
threshold in the test suite would not work either: run-to-run noise on the
development machine alone is about 7%, and numbers differ between machines.

## Decision

Performance is guarded in two parts
([PR #93](https://github.com/ricky-groenewald/py6502/pull/93)):

- **Structure, in pytest.** `tests/test_hot_path.py` runs simulator calls
  under a `sys.setprofile` hook and fails, naming the function, if any
  Python function runs inside them. A control test proves the hook still
  sees Python calls.
- **Throughput, by hand.** [PERFORMANCE.md](../PERFORMANCE.md) holds the
  method, the measuring script and one baseline section per release. Numbers
  are compared before and after, back to back, on the same machine.

There are no timing thresholds in pytest.

## Consequences

- The structure test gives the same answer on every machine. A failure is a
  real failure, with no threshold to raise.
- The test cannot see C-API work inside compiled code, such as a dictionary
  lookup or a call through an untyped reference. Those show up only as lower
  throughput, so a change to the hot path still needs measured numbers.
- A difference under about 7% is treated as noise.
- Baselines are harder to compare over time while the Cython version is not
  pinned ([#92](https://github.com/ricky-groenewald/py6502/issues/92)).
