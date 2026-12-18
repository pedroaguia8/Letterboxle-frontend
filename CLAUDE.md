# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Letterboxle is a Wordle-style daily movie-guessing game, live at letterboxle.pedroaguia8.dev. This repo is the React frontend only. The Go backend is in a separate repository (usually checked out next to this one as `../Letterboxle-backend`), and it owns the API contract.

This repo is public: don't name the server hardware (machine models etc.) in any file, commit message or PR here. Say "the server" or "the prod host". Hardware details belong in the private `homelab` repo.

## Commands

- `npm run dev`: start the Vite dev server
- `npm run build`: production build to `dist/`
- `npm run lint`: run ESLint over the project
- `npm run preview`: serve the production build locally
- `npm test`: run the Vitest unit tests once (`npx vitest` for watch mode)
- `npx vitest run src/movieMatching.test.js -t "ranking"`: run a single test file or a single test by name

Tests sit next to the code as `*.test.js`. So far only pure logic is tested (`src/movieMatching.js`). There are no component tests. CI runs lint, tests and the build (see CI/CD).

## Architecture

- Single-page app with no state-management library. `src/main.jsx` wraps the app in `StrictMode` and `BrowserRouter`. `src/App.jsx` only holds the routes (`/` → `Game`, `/privacy` → `Privacy`, `/about` → `About`, anything else → `NotFound`) and the `Footer` that links to the two static pages. `About` and `Privacy` share `StaticPage.css`. `Privacy` is a placeholder for now.
- `src/Game.jsx` runs the whole game flow. All game state lives in `useState` hooks there. Nothing is saved: a page refresh resets the day's game.
- On mount `Game` makes two independent fetches, each with its own error and retry UI:
  - `GET /api/movie_of_the_day/today` returns the answer and its hint fields.
  - `GET /api/movies` returns the full lightweight `{id, title, year}` list, fetched once and filtered client-side. There's no server-side search.
- Each fetch is defined inside its own `useEffect`, which depends on an attempt counter (`puzzleAttempt` / `movieListAttempt`). Retry increments the counter, so the effect runs again. Don't move the fetches back out into component-level functions: `react-hooks/set-state-in-effect` flags an effect that calls one. Each effect also has an `ignore` flag set by its cleanup, so a response that arrives late (StrictMode's double run in dev, or unmount) doesn't set state.
- The six hints are built in a fixed order in the puzzle fetch: tagline, genre, director, actor 1, actor 2, year. `hints.length` is the maximum number of guesses. Each wrong guess or skip reveals the next hint and adds an emoji to `guessHistory`. That history becomes the Wordle-style share grid that `handleShare` copies to the clipboard.
- Guesses are checked by movie `id`, not by title. The puzzle date is formatted in UTC to match the backend's UTC day boundary.
- `src/MovieSearch.jsx` is a debounced (500ms) autocomplete input. Typing clears the current selection (`onSelectMovie(null)`), which keeps Submit disabled until a suggestion is clicked. It shows the year only when two suggestions share a title, because the year is itself a hint.
- `src/movieMatching.js` (`findSuggestions`) holds the matching and ranking logic. Matching ignores accents and punctuation. Results are ranked in tiers (exact match, title prefix, word prefix, substring), then by shorter title, and capped at `maxSuggestions`. Tiers are ranked before the cap is applied, so an exact match can never be dropped. The test file documents the intended behaviour case by case.
- `src/Modal.jsx` is a generic presentational modal used for the end-of-game summary.
- Search engines: `index.html` holds the title, meta description and a short static intro inside `#root` (React replaces it on load), so the raw HTML has content for crawlers. Each page component renders its own `<link rel="canonical">` (React 19 hoists it into `<head>`); a single one in `index.html` would mark every route as a copy of `/`. `NotFound` renders `<meta name="robots" content="noindex">`, because the SPA fallback answers unknown paths with a 200. `public/sitemap.xml` lists the pages worth indexing (`/`, `/about`): add a new page there, and add `/privacy` once the real policy replaces the placeholder. `public/robots.txt` only adds the `Sitemap:` line; in prod Cloudflare's managed robots.txt is prepended to it and cached (purge `/robots.txt` in Cloudflare after changing it). The site is in Google Search Console under the `pedroaguia8.dev` domain property.
- Styling is plain CSS (`index.css`, `App.css`, `Modal.css`, `Footer.css`, `StaticPage.css`), with no CSS framework. API calls use `fetch`.
- Lint is ESLint 10 flat config (`eslint.config.js`) with `eslint-plugin-react-hooks` 7's `configs.flat.recommended`. In v7 the top-level presets (`configs.recommended` etc.) are legacy eslintrc configs and crash ESLint 10, and `configs.flat['recommended-latest']` adds experimental React Compiler rules.
- API calls use relative `/api/...` paths. In dev, `vite.config.js` proxies `/api` to `http://localhost:8080`, so the Go backend must be running locally for `npm run dev` to work end-to-end. In production, Nginx serves only the static files (see `nginx.conf`, which has an SPA fallback, so `/about` and `/privacy` load on a direct visit). The surrounding reverse proxy routes `/api` to the backend, not this repo.

## Deployment

- `Dockerfile` is a two-stage build: Node (`node:24…-alpine`) builds the Vite app, then `nginxinc/nginx-unprivileged` (mainline `1.31.x-alpine`) serves `dist/` as a non-root user on port 8080 (non-root can't bind ports below 1024, so don't move `nginx.conf` back to 80). Both base images are pinned by version and digest, and Renovate bumps them.
- On the server (rootless Podman under the `apps` user) the app runs from a Podman quadlet that's installed by hand and whose git copy lives in the `homelab` repo (`quadlets/letterboxle-frontend.container`), not here. It joins only the `web` network (Caddy routes to `letterboxle-frontend:8080`; never `db`) and runs with a read-only root, which works because nginx-unprivileged keeps its pid and temp files in `/tmp` (tmpfs under `ReadOnly=true`). Those names are a contract with the `homelab` repo (`docs/04-services.md`); renaming one changes both.

## CI/CD

- `ci.yml`: on PR/push to `main` or `dev`, runs tests and the build in one job, and lint in a separate job. Both use `npm ci` on Node 24. On push to `main` only, it also builds and pushes the image to GHCR.
- `cd.yml`: triggers when the `ci` workflow completes successfully on `main` (not directly on push). The `image` job in `ci.yml` uploads the pinned ref (`ghcr.io/pedroaguia8/letterboxle-frontend:<sha>@sha256:<digest>`) as the `image-ref` artifact; the `deploy` job downloads it from that run and sends only that string over SSH (through Access) as `apps`. The deploy key's forced command (`deploy-app` in the `homelab` repo) pulls the image, swaps the quadlet's `Image=` line, restarts and checks, rolling back if the check fails.
- Its secrets live in the `production` Environment (limited to `main`): `SSH_HOST`, `SSH_USER`, `SSH_KNOWN_HOSTS`, `SSH_PRIVATE_KEY` (this app's own deploy key, usable only for `deploy-app letterboxle-frontend`), plus the shared `TUNNEL_SERVICE_TOKEN_*` (Access service token). The frontend needs no app secrets.

## Git workflow

- Two long-lived branches: `dev` (integration) and `main` (prod). Every change goes on a short-lived branch cut from `dev` and into `dev` through a PR (`gh pr create --base dev`, since `main` stays the default branch). Never push directly to either, except the release fast-forward below.
- Merge PRs into `dev` with a rebase merge (linear history, no merge commits), and delete the branch once it's merged.
- `dev` doesn't deploy anywhere; it only runs CI. Releasing is a separate, deliberate step, done only when asked: open a PR from `dev` into `main` (so CI runs on it), then merge it by fast-forwarding, `git push origin dev:main` (GitHub marks the PR merged). Don't use any GitHub merge button for `dev` → `main`: they all rewrite or add commits, so `main` would diverge from `dev`. Merging to `main` deploys to prod. Never commit to `main` anything that isn't already on `dev`, so the fast-forward always works.
- Renovate (Mend GitHub App, config in `renovate.json`) opens dependency PRs into `dev`, ordinary updates only on the schedule set there (security updates ignore it): it reads its config from `main` (so config changes only apply after a release) and scans `dev`'s files because of `baseBranchPatterns`. If `dev` is ever retired, change `baseBranchPatterns` in the same change, or Renovate silently stops. Dependabot only alerts (it scans `main`, so an open alert means the vulnerable version is live); its security and version update PRs stay off.
- When a Renovate `security` PR merges into `dev`, propose releasing to `main` right away (still ask first) instead of waiting for the next release.
- Don't leave branches lying around. If one exists, run `git log dev..<branch>`: if it prints nothing, the branch is already in `dev`, so delete it; otherwise open a PR for it, or ask before deleting work that isn't in `dev`. Exception: `renovate/*` branches belong to Renovate, which deletes them itself when their PRs merge or close, so leave them alone.
- The same rules apply to the backend repo (`../Letterboxle-backend`).
