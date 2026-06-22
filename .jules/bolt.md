## 2024-06-22 - [Optimize requestAnimationFrame Canvas rendering]
**Learning:** High Garbage Collection pressure and micro-stutters were caused by dynamic string interpolation (`rgba()`) and repeated typed array allocations inside `requestAnimationFrame` loops (`drawStars` and `drawVis`).
**Action:** Instead of dynamically computing color strings in rendering loops, either mutate `globalAlpha` with a constant `fillStyle`, or pre-calculate color arrays. Always hoist array instantiation out of rendering loops.
