## 2026-06-11 - Whitespace Normalization Optimization
**Learning:** Using `re.sub(r'\s+', ' ', s.strip())` is roughly 3x slower in Python than the equivalent string method `" ".join(s.split())`. This is because `str.split()` automatically handles arbitrary contiguous whitespace without the overhead of regex compilation and matching.
**Action:** Default to `" ".join(s.split())` for standard string whitespace normalization instead of regex unless complex pattern matching is specifically required.
