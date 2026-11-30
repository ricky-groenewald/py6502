# 0020. Which frontend library py6502 uses

Status: Open

## Context

The frontend is DearPyGui. To show the emulated screen with sharp pixels,
py6502 needs a DearPyGui built from source with `GL_LINEAR` swapped for
`GL_NEAREST`. The README asks every user to build that patched copy
themselves. Each upstream release risks bringing the blur back, and the
patch is carried forward by hand.

[#33](https://github.com/ricky-groenewald/py6502/issues/33) calls this "a
smell, not yet a rewrite justification" and lists three options, in cost
order:

1. Upstream the fix to DearPyGui as a nearest-neighbour texture option.
2. Switch to `pyimgui`, a thinner wrapper where py6502 sets the texture
   parameters itself.
3. Drop ImGui for a thin raylib, pyglet or SDL2 setup.

It rules out writing a Dear ImGui binding from scratch.
[#21](https://github.com/ricky-groenewald/py6502/issues/21) (v0.3) is older
and lists two other routes: a custom wrapper for ImGui's docking branch, or
forks of DearPyGui and ImGui carried as submodules. The two issues do not
refer to each other, and the first route in #21 is the one #33 rules out.

## Decision

Not made. #33 sets the decision point before v0.2 ships.

## Consequences

Until this is decided:

- Running py6502 needs the patched DearPyGui build.
- The v0.3 theming and packaging work
  ([#21](https://github.com/ricky-groenewald/py6502/issues/21)) has no
  settled target.
- Whatever is chosen must read the simulator's framebuffer in place
  ([ADR 0013](0013-sim-owned-framebuffer.md)).

If the simulator moves into its own process first
([ADR 0019](0019-simulator-in-its-own-process.md)), #33 expects a frontend
swap to cost almost nothing.
