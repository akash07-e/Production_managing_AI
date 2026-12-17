# Studio Command — Production workspace
A decision-first redesign of the supplied frontend assessment. Original instructions: [docs/ASSIGNMENT.md](docs/ASSIGNMENT.md). Design rationale: [docs/DESIGN_DECISIONS.md](docs/DESIGN_DECISIONS.md). [AI usage](docs/AI_USAGE.md).

## Run locally
From the extracted project directory, run `python -m http.server 8000` (or `npm run dev` on systems with python3), then open http://localhost:8000. No dependencies or build step required. Do not open index.html directly.

## Explore
A first-time visit opens the cinematic dark Overview with all 50 tasks, motion enabled and desktop navigation expanded. Light mode and motion controls remain available; explicit preferences persist on subsequent visits.

Overview cards open filtered work views. Use the sidebar to navigate, the dataset selector to switch between 50/0/250 tasks, Ctrl+K for global search, and the top bar for theme and motion. Open any task for details and a copyable follow-up draft. All data is derived from the original JSON and its reference date.

## Architecture
Native ES modules, semantic HTML and CSS custom properties; no runtime dependencies. `src/model.mjs` contains pure data and prioritization logic; `app.js` handles views and interactions; `styles.css` handles responsive themes and motion. The framework-free implementation was selected to avoid build dependencies and preserve the starter's static deployment model.

## Checks
`npm test` runs five model tests. Optional browser smoke: install Python Playwright and Chromium, then run `python tests/browser_smoke.py` from this directory (requires a browser environment that permits local HTTP). Browser checks were attempted in the generation environment but navigation was blocked by its administrator policy; run locally before submission.

## Deploy
Create your own copy of the company's repository, preserve its history, and apply the changes. The ZIP includes a local Git history of development; it is not a remote fork. For Vercel choose Other, no build command, and root output directory; or publish the root as a static site with GitHub Pages/Netlify. Verify both themes and all dataset states before sending links. No deployment has been performed.

For Netlify manual deployment, extract the ZIP and select the project folder containing `index.html` and `data/`. For Git-based deployment, publish the repository root (`.`), with no build command. To retain the included commits, push the extracted Git repository rather than uploading the ZIP as a single file.
