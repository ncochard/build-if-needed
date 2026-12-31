# AGENTS.md

`build-if-needed` is an npm-published CLI that wraps a build script and skips it when
nothing changed: it hashes files matched by `input`/`output` globs (MD5), compares with
the previous run's hashes in `.build-if-needed/<sanitized-script>.json`, and runs
`<npm|yarn> run <script>` only if they differ.

## Commands

- `yarn build` — compile `src/` → `dist/` via `tsc`; the `prebuild` hook runs `yarn lint` first, so this is the full verification step (lint + typecheck + emit).
- `yarn lint` — `eslint src --fix`; it **mutates files**, and Prettier violations are lint errors.
- `yarn watch` — `tsc --watch`.
- There is no test suite and no `test` script. CI is exactly `yarn install --frozen-lockfile && yarn build` on Node 24.

## Gotchas

- Node >= 24 required (`engines`, matches CI).
- ESM everywhere: `"type": "module"` + `module: nodenext` — relative imports must end in `.js` (`./types.js`).
- `tsconfig.json` `include` is only `src/*.ts`: files in subdirectories of `src/` will silently not compile.
- `src/index.ts` is a placeholder stub, but `package.json`'s `main` points at `dist/index.js` — don't delete it.
- `src/get-hash.ts` has a deliberate `throat` type cast with an explanatory comment — don't "fix" it.
- The CLI executes from `dist/` (`bin/build-if-needed.js` imports `../dist/build-if-needed.js`), so rebuild before manually testing CLI changes.
- This repo's own `package.json` has no `build-if-needed` section, so the tool can't be dogfooded here as-is.
- In the GitHub workflows, the `Prepare npm auth config` step deletes the `_authToken` line that `setup-node` writes into `.npmrc` — Yarn 1 crashes without it, and its presence suppresses OIDC publishing. Don't remove it (see `actions/setup-node#1551`).

## Architecture

Flow in `src/build-if-needed.ts` (`main()`): `command.ts` parses `--script` (required) / `--debug` →
`configuration.ts` (cosmiconfig) reads the `build-if-needed` section of the **consuming** project's
package.json → `file-system.ts` expands globs (globby, sorted) → `get-hash.ts` streams per-file MD5
(≤ 50 files open concurrently, aggregated into one hash) → `hashes-cache.ts` loads previous hashes →
`utility.ts` compares → `execute-task.ts` runs the wrapped script via execa (SIGTERM forwarding) →
`after-task.ts` re-saves hashes on success.

- `configuration.ts` always prepends `package.json` to both `input` and `output` globs — editing the config itself forces a rebuild.
- Hashing `output` (not just `input`) is intentional: a deleted/tampered `dist` also triggers a rebuild.
- Types live in `src/types.ts`; shared constants in `src/constants.ts`.

## Release

Every push to `main` (i.e., every merged PR) triggers `release.yml`: bump patch version, push a `v*` tag, and publish to npm — **there is no manual release step**. Publishing uses npm **trusted publishing (OIDC)**, not a stored token; the `Publish to NPM` step relies on the `.npmrc` scrub step, and the package's trusted-publisher entry on npmjs.com must match this repo and `release.yml` exactly.
