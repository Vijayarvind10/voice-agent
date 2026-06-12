## 2026-06-12 - GC Pressure in Canvas Animation Loops
**Learning:** Dynamic string interpolation (e.g., `rgba()`) and array allocation (e.g., `new Uint8Array()`) inside `requestAnimationFrame` loops cause severe Garbage Collection (GC) pressure, leading to micro-stutters.
**Action:** Always hoist array instantiations out of the loop and reuse the same buffer. For dynamic colors, use a pre-calculated array of color strings or mutate `globalAlpha` with a constant `fillStyle` to bypass the string allocation overhead.
