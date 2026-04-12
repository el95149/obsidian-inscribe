# AGENTS.md

## Project

Obsidian plugin ("Inscribe") providing AI-powered inline autocompletion in the editor. Written in TypeScript, bundled with esbuild into a single `main.js` loaded by Obsidian.

## Commands

- `npm run dev` — watch mode with esbuild (no typecheck)
- `npm run build` — **typecheck then bundle**: `tsc -noEmit -skipLibCheck && esbuild production`
- `npm run lint` — not configured; use `npx eslint src/` directly if needed
- No test framework or test scripts exist

## Build output

Single file `main.js` in repo root. It is gitignored and distributed via GitHub Releases.

## Architecture

```
src/main.ts              Plugin entrypoint (Inscribe class)
src/extension/           CodeMirror 6 extension (inline suggestion rendering, session, fetcher)
src/completions/         CompletionService — orchestrates prompt building and provider calls
src/providers/           AI provider implementations (ollama/, gemini/, grok/, openai/, openai-compat/)
src/profile/             ProfileService — per-path profile assignment and option resolution
src/settings/            Settings types, defaults, settings tab UI, deep-merge loader
src/statusbar/           Status bar icon with active/disabled states
```

Key external modules are **not bundled** (listed as `external` in esbuild config): `obsidian`, `electron`, all `@codemirror/*` and `@lezer/*` packages.

## Style

- **Tabs** for indentation (enforced by `.editorconfig`)
- TypeScript strict mode (`noImplicitAny`, `strictNullChecks`)
- ESLint with `@typescript-eslint/recommended`; unused args allowed, `ban-ts-comment` and `no-empty-function` off

## Release

Pushing a git tag triggers `.github/workflows/release.yml`, which builds and creates a **draft** GitHub Release with `main.js`, `manifest.json`, and `styles.css`.

To bump version: `npm run version` updates `manifest.json` and `versions.json` from `package.json` version and stages them. Tags have no `v` prefix (`.npmrc`: `tag-version-prefix=""`).
