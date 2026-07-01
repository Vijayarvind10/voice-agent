## 2024-05-24 - [Fast string normalization in Python]
**Learning:** In Python, for whitespace normalization (trimming and collapsing multiple spaces), using `' '.join(s.split())` is approximately 4x faster than the regex equivalent `re.sub(r'\s+', ' ', s.strip())` as it bypasses the regex engine overhead and automatically strips leading/trailing spaces.
**Action:** Use `' '.join(s.split())` over regex for simple whitespace normalization in hot code paths.
