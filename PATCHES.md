# Boundless patches

This fork carries the patches Boundless needs on the `boundless` branch; `master`
mirrors upstream. It is based on release 0.14.0.

## QuickJS from XiiTang/quickjs

`sys/quickjs` points at the `boundless` branch of `XiiTang/quickjs`, which keeps
QuickJS's stack guard on WASI (see that fork's `PATCHES.md`). Boundless builds
this crate for `wasm32-wasip1` and runs it inside wasmtime, where unbounded
recursion must throw `RangeError` rather than trap the instance.

Regression: Boundless's script runtime test that recurses without end.

## Opt in to the QuickJS heap-denial hook on WASI

Upstream exposes the configured limit but its configured denial follows the
ordinary QuickJS allocation failure path. The WASI binding exposes the hook
from the pinned QuickJS fork so Boundless can trap at that check. An embedder
installs it explicitly. The syntax checker continues to use the default path.

Regression: Boundless's live heap limit test checks the host's typed failure
even when the JavaScript program tries to catch the denial.

## Read the active position for a filename atom

The pinned QuickJS 0.16.2 submodule adds JS_GetActiveLocation. The safe
Atom::active_location wrapper keeps the context and filename together and
returns only coordinates. Boundless's program-guest needs this to avoid
invoking application Error hooks during host calls. The guest call_site tests
exercise the actual RustFunction callback, which adds no QuickJS frame.
Recheck this assumption and the engine patch checklist on upgrade. Retire
the binding when upstream supports the same bounded, hook-free query.

The saved PC must belong to the current operation. The submodule hides
a previous call during implicit callbacks without a reliable position.
Keep None for that nearest frame. Recheck the guest call_site Proxy field
regression and tests/active-location.c when updating either fork.
