## 2026-06-03 - Garbage Collection in requestAnimationFrame
**Learning:** In canvas animation loops (`drawStars`, `drawVis`), string interpolation for colors (`rgba(255,255,255,${alpha})`) and per-frame array allocations (`new Uint8Array()`) cause massive garbage collection pressure, leading to micro-stutters that degrade the visual pipeline.
**Action:** Always hoist array instantiations globally or to component state. For dynamic colors, either pre-calculate arrays of string options or set `fillStyle` to a constant and mutate `globalAlpha` instead to eliminate string allocations.
