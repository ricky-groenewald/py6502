# CLAUDE.md

Guidance for Claude Code working in this repository.

## What this project is

`py6502` is "Emulator of everything 6502" — a cycle-accurate 6502 simulator
(Cython) plus a DearPyGui frontend, aimed at hobbyists, educators, and
retro-computing enthusiasts. The plan is Apple I first (v0.1), NES next
(v0.2), then a full development-tools release (v0.3). Read
[`docs/ROADMAP.md`](docs/ROADMAP.md) for the narrative and GitHub milestones
for the authoritative schedule.

## Canonical docs (read these before large changes)

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — runtime model: how
  `System` / `BusController` / `MOS6502` / peripherals fit together, the
  clocking model, and the frontend loop.
- [`docs/SYSTEM_CONFIG.md`](docs/SYSTEM_CONFIG.md) — the IaC config format
  used to describe machines, the component registry, and the
  `SystemConfig` / `BusSpec` / `MemoryRegion` / `ComponentSpec` dataclasses.
- [`docs/ROADMAP.md`](docs/ROADMAP.md) — milestones, scope, non-goals, and
  git workflow.

The decisions behind them, and the questions still open, are in
[`docs/adr/`](docs/adr/), one per file.

<!-- project-standard: working rules v1 -->
## Documents

- `docs/` holds `ARCHITECTURE.md`, `ROADMAP.md`, `architecture.html` and one file per decision in
  `docs/adr/`, named `NNNN-title.md`.
- Each ADR has a status: Decided (build to it), Proposed (build to it, but confirm), Open (ask
  before assuming) or Superseded (replaced by a later ADR).
- Markdown docs change in the same change as the code they describe.
- `docs/architecture.html` is built from the Markdown and never edited by hand. Rebuild it only when
  the owner asks, in a change of its own, never together with code.

## Repository layout

```
src/py6502/            single top-level package
├── sim/               Cython simulator (the hot path)
│   ├── bus/           Component, BusController, Memory, EmptyAddress
│   ├── cpu/           MOS6502 (cycle-accurate, precomputed dispatch)
│   ├── graphics/      TextDisplay + Font
│   ├── peripherals/   Apple1Display, Apple1Keyboard, future devices
│   ├── system/        System façade + YAML loader + component registry
│   └── assets/        Bundled BIOS ROMs, fonts, preset configs
└── ui/                DearPyGui frontend (Py6502App + windows/widgets/utils)
docs/                  ARCHITECTURE, SYSTEM_CONFIG, ROADMAP, PERFORMANCE, adr/
play/                  Scratch 6502 asm + binaries; not part of the package
```

## Commands

- **Build / install** (rebuilds Cython extensions):
  `pip install -e .` — needed after any change to a `.pyx` or `.pxd`.
- **Run the UI**: `python -m py6502` → `src/py6502/__main__.py` (which
  just calls `Py6502App().run()`).
- **Tests**: `pytest` runs the unit tests under `tests/` in under a
  second. There is no CI yet. The Klaus Dormann and Bruce Clark
  conformance suites run by hand until runners land under `scripts/`
  (see `docs/ROADMAP.md`).
- **Python**: `>=3.12`. Compile flags in `setup.py`: `-O3 -march=native -flto`
  (tuned for the host CPU — expect rebuilds when moving machines).

## Workflow and expectations

- **Git**: every feature lands via a PR from a feature branch into `dev`.
  Versioned releases PR `dev` → `main`. Never force-push `main` or `dev`.
  See `docs/ROADMAP.md` §Git workflow. **Every commit and PR goes
  through the `/commit` skill** — it enforces the protected-branch
  gate, feature-branch naming, and commit-message shape. Never run
  `git commit` or `gh pr create` out-of-band.
- **Commit messages**: keep them as concise as the change allows — a
  single imperative headline is ideal; a short body is fine when the
  change spans multiple concerns and the *why* isn't obvious from the
  diff. Do **not** add a `Co-Authored-By: Claude …` trailer or any
  variation of it. Human authorship is the default.
- **Scope discipline**: don't add error handling, abstractions, or
  backwards-compat shims beyond what the task requires. Don't design for
  hypothetical future requirements — when a future requirement actually
  arrives, refactor then.
- **No drive-by refactors**: if you spot something unrelated that looks
  wrong, leave a GitHub issue, don't fix it in the same PR.
- **Documentation**: the three docs above are the contract. If a change
  invalidates anything in them, update the doc in the same PR as the code.
- **Issue and PR numbers live in `docs/` only.** GitHub already links
  each change to its issue and PR. Everywhere else (code, tests,
  `CLAUDE.md` files, READMEs, skills, agents) describe the behaviour or
  constraint in words, or point at the `docs/` section that carries the
  number. The one exception is README's link to the upstream DearPyGui
  issue, which is another project's tracker. `play/`, commit messages
  and PR bodies are outside this rule.
- **Performance**: the simulator's hot-path rules live in
  `src/py6502/sim/CLAUDE.md` and are load-bearing. When in doubt, "no Python
  loops in steady state" is the one rule that outranks everything.

## What not to touch

- `play/` — Ricky's scratchpad. Don't normalise or refactor anything under
  it; treat it as read-only input data.
