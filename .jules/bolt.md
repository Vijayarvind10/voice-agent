## 2024-11-20 - Animation Loop Array Instantiation Avoidance
**Learning:** Instantiating objects like `new Uint8Array` inside `requestAnimationFrame` hooks creates significant garbage collection overhead, leading to micro-stutters and frame drops. String interpolation for things like `fillStyle` also introduces measurable overhead inside tight loops.
**Action:** Always hoist reusable buffers out of animation loops. Allocate `visDataArray = new Uint8Array(...)` once when the analyzer is created, and reuse it inside the loop. Avoid string interpolation in loops when pre-calculating an array of colors is possible.

## 2024-11-20 - Global Regex Compilation Performance Gain
**Learning:** Functions that are executed often on every message pass (`normalise`, `split_commands`) used dynamic regular expression compilation via `re.split` and `re.sub`. Compiling these regexes globally once (e.g. `RE_COMMAND_SPLIT`) prevents repeated compilation overhead.
**Action:** Always pre-compile frequently used regexes as module-level constants to eliminate continuous parsing overhead and improve runtime speed.
