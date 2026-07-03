## 2024-05-24 - Canvas GC Pressure in requestAnimationFrame
**Learning:** Instantiating `new Uint8Array` or dynamically creating `rgba(...)` strings inside a `requestAnimationFrame` loop (like `drawVis` and `drawStars` in `index.html`) causes significant Garbage Collection pressure and micro-stutters.
**Action:** Hoist typed arrays and precalculate static color arrays (or use constant `fillStyle` with `globalAlpha` mutation) outside the loop to maintain a stable memory footprint at 60fps.
