## 2026-06-27 - Canvas Rendering GC Optimizations
**Learning:** High GC pressure in Canvas loops (e.g. `requestAnimationFrame`) can cause micro-stutters when repeatedly creating objects or strings (like dynamic `rgba()` calls or instantiating `Uint8Array` per frame).
**Action:** Hoist array creations globally or at the component level, and use constant `fillStyle` with `globalAlpha` or precalculate colors to avoid dynamic string creation in hot paths.
