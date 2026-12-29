# @lazyconfig/presets

## 1.0.0

### Major Changes

- [#145](https://github.com/ruben-omh/lazyconfig/pull/145) [`6aeb8ff`](https://github.com/ruben-omh/lazyconfig/commit/6aeb8ff9f012f695fdcc1a0c67761f08d8c0aa0e) Thanks [@ruben-omh](https://github.com/ruben-omh)! - Support Rollup 5 alongside Rollup 4.

  - Widen the `rollup` peer range to `^4.0.0 || ^5.0.0`.
  - Raise the optional plugin peer floors to their Rollup-5-aware releases: `@rollup/plugin-json` `^6.2.0`, `@rollup/plugin-replace` `^6.1.0`, `@rollup/plugin-terser` `^1.1.0` (all still support Rollup 4).
  - Raise the minimum Node to `>=22.22.0`, matching Rollup 5's engine requirement. This is a breaking change for consumers still on Rollup 4 and Node 22.0-22.21.

  No `defineConfig` API change — the preset emits the same `RollupOptions`.

  `@lazyconfig/presets` depends on `@lazyconfig/rollup` and re-exports it from `@lazyconfig/presets/rollup`, so the new Node `>=22.22.0` floor propagates to every `presets` consumer. Its bump is therefore `major`, not the automatic internal-dependency patch, and its own `engines.node` is raised to match.

### Patch Changes

- Updated dependencies [[`6aeb8ff`](https://github.com/ruben-omh/lazyconfig/commit/6aeb8ff9f012f695fdcc1a0c67761f08d8c0aa0e)]:
  - @lazyconfig/rollup@1.0.0
  - @lazyconfig/eslint@0.1.2
  - @lazyconfig/jest@0.2.1

## 0.2.1

### Patch Changes

- Updated dependencies [[`fafc747`](https://github.com/ruben-omh/lazyconfig/commit/fafc74794e3b4f9e470c28705c1ced035c551577)]:
  - @lazyconfig/rollup@0.1.3
  - @lazyconfig/eslint@0.1.2
  - @lazyconfig/jest@0.2.1

## 0.2.0

### Minor Changes

- [`264718a`](https://github.com/ruben-omh/lazyconfig/commit/264718a7f4095e44a0e8eaeaa1e8474fad0774f1) Thanks [@ruben-omh](https://github.com/ruben-omh)! - Add CommonJS support to the `rollup`, `jest`, and `eslint` preset subpaths. They now ship dual ESM/CJS builds, so `@lazyconfig/presets/{rollup,jest,eslint}` resolve under both `import` and `require` (previously ESM-only, which broke CommonJS config files).

### Patch Changes

- Updated dependencies [[`264718a`](https://github.com/ruben-omh/lazyconfig/commit/264718a7f4095e44a0e8eaeaa1e8474fad0774f1)]:
  - @lazyconfig/eslint@0.1.2
  - @lazyconfig/jest@0.2.1
  - @lazyconfig/rollup@0.1.2

## 0.1.2

### Patch Changes

- Updated dependencies [[`63072b3`](https://github.com/ruben-omh/lazyconfig/commit/63072b307e9205fb8823feab7af67f3e5dec2c64)]:
  - @lazyconfig/commitlint@0.1.1

## 0.1.1

### Patch Changes

- Updated dependencies [[`a7ec1dc`](https://github.com/ruben-omh/lazyconfig/commit/a7ec1dcc479bff5bc5b528ee89fba25db589f39e), [`9ea8ce1`](https://github.com/ruben-omh/lazyconfig/commit/9ea8ce13089f4bb451a22dd4cc7125d87c6fa292), [`91fa1ef`](https://github.com/ruben-omh/lazyconfig/commit/91fa1efc1785d1aa7f6a8272fb593b3954044ee3), [`8aa77eb`](https://github.com/ruben-omh/lazyconfig/commit/8aa77eb1f25682f78816c3e678bfed2dba25da15), [`0c9b671`](https://github.com/ruben-omh/lazyconfig/commit/0c9b671890fb07b47f3bd106f72d31bd0cab14cf)]:
  - @lazyconfig/eslint@0.1.1
  - @lazyconfig/jest@0.2.0
  - @lazyconfig/rollup@0.1.1

## 0.1.0

### Minor Changes

- [`4af3b37`](https://github.com/ruben-omh/lazyconfig/commit/4af3b37cb24bf9b28c471c33348171245d85bbed) Thanks [@ruben-omh](https://github.com/ruben-omh)! - Initial public release of the @lazyconfig preset packages.

### Patch Changes

- Updated dependencies [[`4af3b37`](https://github.com/ruben-omh/lazyconfig/commit/4af3b37cb24bf9b28c471c33348171245d85bbed)]:
  - @lazyconfig/api-extractor@0.1.0
  - @lazyconfig/commitlint@0.1.0
  - @lazyconfig/eslint@0.1.0
  - @lazyconfig/jest@0.1.0
  - @lazyconfig/prettier@0.1.0
  - @lazyconfig/rollup@0.1.0
  - @lazyconfig/tsconfig@0.1.0
