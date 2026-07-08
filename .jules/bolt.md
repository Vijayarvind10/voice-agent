## 2025-02-12 - Prevent Garbage Collection Pressure in requestAnimationFrame loops
**Learning:** In `index.html` canvas animation loops (`drawStars` and `drawVis`), using dynamic string interpolation for colors (`rgba(...)`) and array instantiation (`new Uint8Array()`) every frame causes high Garbage Collection pressure, leading to micro-stutters.
**Action:** Hoist array instantiations (`new Uint8Array()`) out of the loop and reuse the same buffer. Use constant `fillStyle` strings and mutate `globalAlpha` instead of creating new dynamic `rgba()` strings on every frame.
