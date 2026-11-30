# 0014. The license is PolyForm Noncommercial 1.0.0

Status: Decided

## Context

`LICENSE` was a single copyright line. The README and the roadmap described
non-commercial terms, but nothing granted anyone the right to use, change or
share the code. In law that means all rights reserved.

## Decision

py6502 is licensed under the PolyForm Noncommercial License 1.0.0
([PR #87](https://github.com/ricky-groenewald/py6502/pull/87)). It is free
to use, change and share for personal, hobby, research, educational,
non-profit and public-sector purposes. Commercial use is not permitted, and
copyright is retained.

It was chosen because it says what the README already promised, is
professionally drafted, and has an SPDX identifier that tooling understands.

- `LICENSE` holds the full text, and `NOTICE` holds the required notice
  line.
- `pyproject.toml` declares `license = "PolyForm-Noncommercial-1.0.0"`, which
  needs `setuptools>=77`.

## Consequences

- py6502 is source-available, not OSI open source.
- Outside contributions come under the same terms.
- Distributors must keep the `NOTICE` line with every copy.
- Third-party material with other terms needs care before it is bundled
  ([ADR 0012](0012-gpl-test-binaries-fetched-at-run-time.md)).
