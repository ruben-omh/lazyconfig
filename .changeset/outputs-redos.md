---
"@lazyconfig/rollup": patch
---

Replace the output-directory normalization regex with linear string
scans. The previous pattern used two unbounded quantifiers under a
global alternation, which could backtrack polynomially on
slash-heavy `outputDir` values (CodeQL `js/polynomial-redos`). Behavior
is unchanged.
