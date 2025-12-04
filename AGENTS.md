# Repository Guidelines

## Project Structure & Module Organization
- `src/` contains the playable game: core logic (`main.js`, `player.js`, `object.js`), world data (`monsterdata.js`, `mazes.js`), UI (`display.js`, `buttons.js`, `larn.html`, `larn.css`), and shared helpers in `src/common/`. Scoreboard UI lives in `src/score/`; TV/live viewing assets in `src/tv/`; service workers in `src/workers/`. Images are under `src/img/`.  
- `dist/` holds built bundles per environment (`dist/larn`, `dist/alpha`, etc.). `larn-temp/` is an intermediate transpile/minify target created during builds.  
- Docs and history live at `README.md`, `history.md`, and `TODO.md`.

## Build, Test, and Development Commands
- `npm install` installs Babel and Uglify for the toolchain.  
- `npm run build` transpiles with Babel, minifies with Uglify, and copies assets into `dist/larn/` for a production-like local run. Open `dist/larn/larn.html` in a browser or run `python3 -m http.server 8000` from the repo root and visit `http://localhost:8000/dist/larn/larn.html`.  
- `npm run watch` keeps Babel running and writes to `larn-temp/` for quick iteration; pair with a static server pointed at `src/` or `larn-temp/`.  
- `npm run clean` (or `npm run deployclean`) removes build artifacts and deploy outputs; run before packaging.  
- `npm run buildalpha|buildbeta|buildprod` generate environment-specific artifacts and stage them under `dist/`.

## Coding Style & Naming Conventions
- JavaScript is transpiled via Babel; stick to the ES features already in use.  
- Use 2-space indentation, single quotes, and semicolons consistent with existing files. Favor small, pure functions; rely on shared utilities from `src/common/` instead of duplicating helpers.  
- Lower camelCase for variables/functions, UpperCamelCase only for constructor-like patterns, and ALL_CAPS for config constants (see `src/common/larn_config.js`). Keep file-level globals tidy and grouped near the top.

## Testing Guidelines
- No automated tests exist; use manual verification. After changes, run `npm run build` and smoke-test `dist/larn/larn.html` for a full play loop, console cleanliness, and scoreboard interactions.  
- For gameplay-affecting changes, test WIZARD/dev flows if applicable (see `devmode.js`) and confirm saved games still load (`savelev.js`).  
- When altering UI, capture before/after screenshots from the built `dist/larn/` view.

## Commit & Pull Request Guidelines
- Prefer short, present-tense summaries similar to existing history (“Add mobile controls,” “Trim load time”).  
- PRs should state purpose, key changes, and manual test steps (commands and URLs). Link related issues and include screenshots or GIFs for visible changes.  
- Note any impacts to deployment artifacts (`dist/` contents) and call out whether secrets or external endpoints were touched. Avoid committing credentials; use `secrets.sh` for local injections when needed.

## Security & Configuration Tips
- Do not commit API keys or scoreboard tokens. The build calls `./secrets.sh larn-temp` to inject local-only values; keep that script untracked or sanitized.  
- Minified bundles can hide regressions—always keep source changes in `src/` as the single source of truth, regenerating `dist/` only when required for deployment.
