# Repository Guidelines

## Project Structure & Module Organization
The runnable source lives in `pour-water/`. `App.vue` declares global lifecycle hooks, `main.js` bootstraps the Vue/uni-app runtime, and each scene resides in `pages/<name>/index.vue` (currently only `pages/index`). Global route metadata is centralized in `pages.json`, while cross-platform capabilities and permissions live in `manifest.json`. Use `static/` for imported assets and `uni.scss` for shared tokens or responsive units.

## Build, Test, and Development Commands
This project is designed for the HBuilderX toolchain, so open the `pour-water` directory in HBuilderX and rely on its integrated tasks:
- `Run -> Run to Browser (H5)` watches the codebase and gives the fastest feedback loop.
- `Run -> Run to App (Android/iOS Simulator)` validates device-specific styling and sensors.
- `Release -> Build -> Web (H5)` emits production assets under `unpackage/dist/build/h5`.
If you add a `package.json` via HBuilderX (`Tools -> Create npm project config`), you can mirror those flows with the CLI: `npm install`, `npm run dev:h5`, `npm run dev:mp-weixin`, and `npm run build:h5`.

## Coding Style & Naming Conventions
Follow uni-app defaults: two-space indentation, single quotes in JavaScript, and lowercase-kebab component folders (`pages/pour-level`). Keep styles within the `<style>` block of each `.vue` file, prefer `rpx` units for layout, and surface shared colors or spacing through `uni.scss`. Place helper utilities inside `common/` (create the folder if needed) and import them with relative aliases.

## Testing Guidelines
No automated tests ship yet; new features should include either unit tests (use `@vue/test-utils` + `vitest` inside `tests/unit/*.spec.js`) or reproducible manual checklists documented in the PR. Name specs after the component under test (`index.spec.js`). Before merging, always exercise the pour interaction end-to-end on at least one H5 target and one mini-program target to catch platform quirks.

## Commit & Pull Request Guidelines
Adopt Conventional Commits (`feat: add new level mechanic`, `fix: handle overflow`) so change intent is obvious and changelog-friendly. Each PR should link the related issue, describe platform coverage (H5, Android, iOS, or mini-program), and attach screenshots or screen recordings when UI changes. Keep PRs small, self-reviewed, and mention manual test cases executed.

## Configuration & Platform Tips
Update `pages.json` whenever you create a new route so the navigation bar titles remain accurate. `manifest.json` controls permissions and SDK toggles—double-check platform flags before releasing. Store secrets (analytics keys, etc.) outside the repo and inject them with HBuilderX environment variables or CI secrets rather than hardcoding them.
