---
"@lazyconfig/rollup": major
"@lazyconfig/presets": major
---

Support Rollup 5 alongside Rollup 4.

- Widen the `rollup` peer range to `^4.0.0 || ^5.0.0`.
- Raise the optional plugin peer floors to their Rollup-5-aware releases: `@rollup/plugin-json` `^6.2.0`, `@rollup/plugin-replace` `^6.1.0`, `@rollup/plugin-terser` `^1.1.0` (all still support Rollup 4).
- Raise the minimum Node to `>=22.22.0`, matching Rollup 5's engine requirement. This is a breaking change for consumers still on Rollup 4 and Node 22.0-22.21.

No `defineConfig` API change — the preset emits the same `RollupOptions`.

`@lazyconfig/presets` depends on `@lazyconfig/rollup` and re-exports it from `@lazyconfig/presets/rollup`, so the new Node `>=22.22.0` floor propagates to every `presets` consumer. Its bump is therefore `major`, not the automatic internal-dependency patch, and its own `engines.node` is raised to match.
