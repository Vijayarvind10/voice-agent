
## 2026-06-10 - Reduce Garbage Collection Pressure in Animation Loops
**Learning:** High Garbage Collection pressure is caused by allocating objects (like arrays or dynamic strings e.g. `rgba()`) within 60fps animation loops (`requestAnimationFrame`). In JavaScript, `new Uint8Array()` and string interpolation `rgba(...)` inside a loop will force the garbage collector to work harder, leading to micro-stutters in the UI.
**Action:** Always hoist array instantiations (like `Uint8Array`) out of the `requestAnimationFrame` loop, and initialize them globally or at the component level to re-use the same buffer. For dynamic colors, use a constant `fillStyle` string with `globalAlpha` or pre-calculate color arrays.
