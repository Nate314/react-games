# react-games

A small static site of five browser games built with React 19, TypeScript and Vite: Flappy Finch, Floaty Stars, Game of Life, Snake and Tetris. It is on Firebase Hosting at https://games.nathangawith.com/, served from the `docs/` folder.

Every page has a header with the page title, a light and dark toggle (it follows your system setting until you use it, and the choice is saved only after that), and a back link: to the game menu from a game or the 404 page, and to nathangawith.com from the menu. Game pages also have a maximize button that hides the header and gives the game the full window; games resize live without restarting, and the small button at the top right brings the header back. Boards and sprites keep their own colors.

## Quick start

With Docker (no local Node install needed):

```shell
docker compose up
```

Or use the launcher ([compose-launcher](https://github.com/Nate314/compose-launcher), a git submodule fetched on first run), which picks a free port, writes `.env` and prints the URL. Ports and URLs are set in `run.conf`:

```
./run.sh          # macOS, Linux, Git Bash
.\run.ps1         # Windows PowerShell
```

Any arguments are passed on to `docker compose`, for example `./run.sh down`.

## Development

```shell
npm ci
npm run dev
```

| Command | What it does |
|---|---|
| `npm run dev` | Vite dev server with hot reload |
| `npm run build` | Type-check with `tsc`, then build to `docs/` |
| `npm run preview` | Serve the production build locally |
| `npm test` | Unit tests (Vitest, Testing Library) |
| `npm run test:e2e` | End-to-end tests (Playwright, includes axe accessibility checks) |
| `npm run test:e2e:docker` | Same e2e suite, run in Docker against the `web` service, no local Playwright install needed |

## Build output

`npm run build` writes to `docs/` (emptying it first), which `.github/workflows/firebase-hosting.yml` deploys to Firebase Hosting on every push to `master`. Deep links load the single page app through the rewrite in `firebase.json`. Commit the rebuilt `docs/` when you change the app. See `hosting-options.md` for alternatives.

## Dependencies

Dependabot alerts and security updates are enabled, so a pull request is opened when a dependency has a published vulnerability. `npm audit` currently reports 0 vulnerabilities.
