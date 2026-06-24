## 2026-06-24 - Avoid GC Pressure in requestAnimationFrame

**Learning:** In visualizer loops running at 60fps (via `requestAnimationFrame`), inline array instantiations (like `new Uint8Array(...)`) and string interpolations for colors (like `rgba(..., ${...})`) cause significant Garbage Collection (GC) pressure, leading to micro-stutters.

**Action:** Hoist array instantiations out of the loop and reuse a single buffer. Pre-calculate static string arrays for things like colors, or use `ctx.globalAlpha` combined with a constant string to avoid dynamic string generation during rendering.