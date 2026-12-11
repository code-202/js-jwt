# Changelog

## 4.0.2

### Fixes

- JavaScript source maps (`build/*.js.map`) now embed their sources (`inlineSources`, which writes `sourcesContent`), so debuggers and bundlers can display the original TypeScript without the sources on disk.
- The published package now includes `src/`, so the `sources` referenced by the source maps resolve. Previously webpack printed `Failed to parse source map` for this package.

## 4.0.1

### Additions

- `TokenRequest` is now exported from the package root (non-breaking).

## 4.0.0

### Breaking changes

- **`mobx` is now a peer dependency** (`^7`) instead of a regular dependency. The application must install `mobx` itself, so that a single copy of mobx is shared with `mobx-react` / `mobx-react-lite` and the rest of the application.
- **ESM only**: the published `build/` output is ES modules. No CommonJS output is provided. Consumers must use `import` (or a bundler supporting ESM).
- **`exports` field added**: only the package root (`@code-202/jwt`) and `@code-202/jwt/package.json` can be imported. Deep imports into `build/` (for example `@code-202/jwt/build/store.js`) are no longer resolvable.
- `typings` replaced by `types` (`build/index.d.ts`); `module` field added.
- Package now publishes only the `build/` directory (`files` field).

### Fixes

- Removed stale compiled files `build/logout-request.*` and `build/refresh-token-request.*`. They had no matching source and used `require()`, which broke ESM loading.

### Migration

```sh
yarn add @code-202/jwt@^4 mobx@^7
```

## 3.0.2

- Previous release (`mobx` in `dependencies`).
