# Repository Guidelines

This guide helps contributors work effectively in Sabaki. Keep changes small, prefer clear commits, and align with the patterns below.

## Project Structure & Module Organization
- `src/main.js` is the Electron entry; `menu.js`, `setting.js`, and `updater.js` configure menus, preferences, and updates.
- Preact renderer code lives in `src/components`; shared logic is in `src/modules`; localization helpers are in `src/i18n.js`.
- Static assets are in `img/`, `style/`, and `data/`. Docs live under `docs/` (see `guides/building-tests.md`). CI/build helpers are in `ci/`, `build/`, and `webpack.config.js`.
- Tests sit in `test/` with fixtures under `gib/`, `ngf/`, `ugf/`, and `engines/`. Release outputs are written to `dist/` when you build installers.

## Build, Test, and Development Commands
- `npm install` — install dependencies.
- `npm run watch` — dev bundling via webpack with auto-formatting watcher.
- `npm start` — launch the Electron app against the dev bundle.
- `npm run bundle` — production bundle; used by all packaging commands.
- `npm run build` — create unpacked Electron app under `dist/`.
- `npm run dist:{macos,linux,win32,win64,...}` — platform-specific installers/archives.
- `npm run format` / `npm run format-check` — apply or verify Prettier styling.
- `npm test` — Mocha suite (ESM-enabled) in `test/`.

## Coding Style & Naming Conventions
- Prettier enforced: no semicolons, single quotes, no bracket spacing, prose wrap always, 2-space indent. Run `npm run format` before sending code.
- Prefer `const`/`let`; keep modules small and pure where possible. Components in `src/components` use PascalCase; utilities/modules favor lower camelCase filenames.
- Keep UI strings in localization helpers when applicable; avoid platform-specific code paths.

## Testing Guidelines
- Add or extend Mocha specs in `test/*Tests.js`; co-locate fixtures under the matching protocol folder when parsing formats.
- Aim for deterministic tests; prefer unit-level coverage for new modules and parsers.
- Run `npm test` before pushing; include new cases for bug fixes to prevent regressions.

## Commit & Pull Request Guidelines
- Use short, imperative commit messages (e.g., "update menu shortcuts"); keep one logical change per commit when possible.
- Ensure `npm run format` and `npm test` pass locally; mention any platform you verified (macOS/Linux/Windows).
- Reference the related issue in the PR description, summarize behavior changes, and include screenshots or steps when UI is affected.
