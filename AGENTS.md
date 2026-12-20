# Repository Guidelines

## Project Structure & Module Organization

PunyGuard is a TypeScript Chrome extension that blocks deceptive navigation.

- `src/`: concept folders `blocking/`, `settings/`, `warning-page/`, `service-worker-navigation/`, and `i18n/`; coordinators live at the root. Unit tests sit beside source files; shared fakes live in `src/test-support/`.
- `e2e/`: Playwright scenarios and browser/server fixtures in `e2e/support/`.
- `scripts/`: build and icon generation; `assets/icon.svg` supplies `icons/`; `_locales/` contains English and Japanese catalogs.
- `manifest.json`: extension configuration. `dist/` is generated output.
- `CONTEXT.md`: vocabulary. `docs/decisions.md`, `docs/adr/`, and the plans in `tasks/`: decisions, requirements, and plans up to 2026-12-20, frozen. Later decisions live in the Obsidian Vault and new tasks in Plane (see `CLAUDE.md`); `tasks/lessons.md` is still updated.

## Build, Test, and Development Commands

Use the Nix-provided Node.js and pnpm. Run `direnv allow` and `pnpm install` initially. Agent shells must prefix commands with `direnv exec .`.

- `pnpm run build`: bundle the unpacked extension into `dist/`; load it through `chrome://extensions`.
- `pnpm run build:watch`: rebuild after edits.
- `pnpm run check`: typecheck, oxlint, formatting check, and unit coverage.
- `pnpm run test:run`: run unit tests once; `pnpm test` watches changes.
- `pnpm exec playwright install chromium`: install the E2E browser once.
- `pnpm run test:e2e`: build, then run Playwright.
- `pnpm run format`: format with oxfmt.

## Coding Style & Naming Conventions

Use strict TypeScript, two-space indentation, double quotes, semicolons, and explicit `.ts` import extensions. Follow existing camelCase identifiers and kebab-case filenames. Use oxlint and oxfmt.

Mark browser integration with `*.entry.ts`, `*.chrome.ts`, or `*.dom.ts`; other source modules remain pure. Never import entry points. Feature folders share `blocking/`, `settings/`, and `i18n/`; oxlint enforces import boundaries.

## Testing Guidelines

Use Vitest for `src/**/*.test.ts` and Playwright for `e2e/**/*.spec.ts`. Name tests after observable behavior. Coverage requires 80% each for lines, functions, branches, and statements. Browser integration files are covered through E2E tests. Run `pnpm run check` and `pnpm run test:e2e` before submitting; language E2E tests run only on Linux.

## Commit & Pull Request Guidelines

Follow Conventional Commits, as in `fix: treat the unspecified address :: as a private IP address`. Describe the problem, resulting behavior, and validation in PRs; link relevant issues and include screenshots for UI changes.

## Compatibility & Configuration

Preserve stored settings keys, rule IDs, and bundled output filenames. Consult ADR-0005 before changing persistence. Do not add to `docs/decisions.md` or `docs/adr/`; record new decisions in the Obsidian Vault as described in `CLAUDE.md`. Keep template-managed documents unchanged; update the template with `nix run .#update`, never `nix flake update`.
