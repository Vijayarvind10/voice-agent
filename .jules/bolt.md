## 2024-05-15 - [Animation Loop GC Pressure]
**Learning:** In frontend canvas animation loops (like `drawStars` and `drawVis`), string-interpolated colors and repeated array instantiations (like `new Uint8Array()`) run 60 times a second and create significant Garbage Collection pressure, causing micro-stutters.
**Action:** Always hoist array instantiations out of the `requestAnimationFrame` loop, pre-calculate constant color arrays, and use `globalAlpha` combined with solid string colors to avoid creating new string objects on every frame.
