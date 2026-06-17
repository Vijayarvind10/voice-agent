## 2024-05-18 - Animation loop memory optimizations
**Learning:** Running `requestAnimationFrame` loops like `drawStars` and `drawVis` that allocate memory per-frame (e.g. `new Uint8Array(...)`, or string interpolated `rgba(...)`) creates excessive garbage collection pressure, leading to micro-stutters.
**Action:** Always hoist object and array allocations out of the animation loops, and avoid generating dynamic strings per frame where possible (e.g., using Canvas API's `globalAlpha` combined with constant string hex colors).
