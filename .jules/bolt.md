## 2025-02-14 - Canvas Animation Garbage Collection
**Learning:** In frontend canvas animations (`requestAnimationFrame`), dynamic string interpolation (like `rgba()`) and inline array instantiations (`new Uint8Array()`) run 60 times a second, creating massive garbage collection pressure and micro-stutters.
**Action:** Always pre-calculate colors into arrays, mutate `globalAlpha` with constant `fillStyle` instead of dynamic strings, and hoist typed array allocations out of the animation loop.
