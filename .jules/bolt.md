## 2025-02-28 - Avoid String Interpolation in Canvas requestAnimationFrame
**Learning:** In `index.html` canvas animation loops (e.g., `drawStars` and `drawVis`), using dynamic string interpolation for colors (like `rgba(255,255,255,${alpha})`) causes extremely high Garbage Collection pressure resulting in micro-stutters.
**Action:** Use constant `fillStyle` strings and mutate `globalAlpha` instead, or precalculate color arrays to optimize rendering performance.

## 2025-02-28 - Fast Whitespace Normalization
**Learning:** In Python, for whitespace normalization (trimming and collapsing multiple spaces), using `' '.join(s.split())` is approximately 4x faster than the regex equivalent `re.sub(r'\s+', ' ', s.strip())` as it bypasses the regex engine overhead and automatically strips leading/trailing spaces.
**Action:** Use `' '.join(s.split())` for general whitespace normalization in hot paths.
