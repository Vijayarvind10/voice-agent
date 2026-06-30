
## 2024-11-20 - Canvas Animation GC Pressure
**Learning:** In canvas animation loops like `drawVis` and `drawStars`, instantiating objects like `Uint8Array` and using dynamic string interpolation for colors (e.g., `rgba()`) on every frame creates significant Garbage Collection pressure, leading to micro-stutters.
**Action:** Hoist array instantiations out of animation loops to reuse buffers globally. Use constant `fillStyle` strings and modify `globalAlpha` instead of interpolating strings on every frame to optimize rendering performance.
