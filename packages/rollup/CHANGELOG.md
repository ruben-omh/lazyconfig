# @lazyconfig/rollup

## 1.0.0

### Major Changes

- [#145](https://github.com/ruben-omh/lazyconfig/pull/145) [`6aeb8ff`](https://github.com/ruben-omh/lazyconfig/commit/6aeb8ff9f012f695fdcc1a0c67761f08d8c0aa0e) Thanks [@ruben-omh](https://github.com/ruben-omh)! - Support Rollup 5 alongside Rollup 4.

  - Widen the `rollup` peer range to `^4.0.0 || ^5.0.0`.
  - Raise the optional plugin peer floors to their Rollup-5-aware releases: `@rollup/plugin-json` `^6.2.0`, `@rollup/plugin-replace` `^6.1.0`, `@rollup/plugin-terser` `^1.1.0` (all still support Rollup 4).
  - Raise the minimum Node to `>=22.22.0`, matching Rollup 5's engine requirement. This is a breaking change for consumers still on Rollup 4 and Node 22.0-22.21.

  No `defineConfig` API change — the preset emits the same `RollupOptions`.

  `@lazyconfig/presets` depends on `@lazyconfig/rollup` and re-exports it from `@lazyconfig/presets/rollup`, so the new Node `>=22.22.0` floor propagates to every `presets` consumer. Its bump is therefore `major`, not the automatic internal-dependency patch, and its own `engines.node` is raised to match.

## 0.1.3

### Patch Changes

- [`fafc747`](https://github.com/ruben-omh/lazyconfig/commit/fafc74794e3b4f9e470c28705c1ced035c551577) Thanks [@ruben-omh](https://github.com/ruben-omh)! - Replace the output-directory normalization regex with linear string
  scans. The previous pattern used two unbounded quantifiers under a
  global alternation, which could backtrack polynomially on
  slash-heavy `outputDir` values (CodeQL `js/polynomial-redos`). Behavior
  is unchanged.

## 0.1.2

### Patch Changes

- [`264718a`](https://github.com/ruben-omh/lazyconfig/commit/264718a7f4095e44a0e8eaeaa1e8474fad0774f1) Thanks [@ruben-omh](https://github.com/ruben-omh)! - Fix type resolution for CommonJS consumers. Removed the top-level `types` entry in the package `exports` that shadowed the per-condition `.d.mts`/`.d.cts` declarations, which caused `@arethetypeswrong/cli` to report the CJS build as masquerading as ESM. `require` consumers now resolve the correct `.d.cts` types.

## 0.1.1

### Patch Changes

- [`8aa77eb`](https://github.com/ruben-omh/lazyconfig/commit/8aa77eb1f25682f78816c3e678bfed2dba25da15) Thanks [@ruben-omh](https://github.com/ruben-omh)! - Stop emitting bundles at the filesystem root when `outputDir` normalises to nothing.

  `outputDir` has its leading `./` or `/` and any trailing slashes stripped. For values consisting only of those characters — `"./"`, `"/"`, `""`, or whitespace — stripping consumed the entire string, and the output path was then built as `"" + "/" + file`, producing an absolute path like `/my-lib.mjs` that points at the filesystem root. The normalisation now falls back to `"."`, so those values resolve to the current directory as intended.

  Directories that survive normalisation are unaffected.

- [`0c9b671`](https://github.com/ruben-omh/lazyconfig/commit/0c9b671890fb07b47f3bd106f72d31bd0cab14cf) Thanks [@ruben-omh](https://github.com/ruben-omh)! - Warn once per format when a UMD or IIFE bundle is missing its `name`.

  The check ran inside the per-output loop even though it depends only on the format and the bundle, so an array format config such as `umd: [devItem, prodItem]` printed the identical warning once per item. It now runs once per format.

  Also corrects documentation that referred to a `suffix` field on `FormatOutputOptions` — the field is `ext` — and states plainly that format-level `plugins` replace their shared counterpart per plugin rather than deep-merging, which is what the implementation has always done.

## 0.1.0

### Minor Changes

- [`4af3b37`](https://github.com/ruben-omh/lazyconfig/commit/4af3b37cb24bf9b28c471c33348171245d85bbed) Thanks [@ruben-omh](https://github.com/ruben-omh)! - Initial public release of the @lazyconfig preset packages.
