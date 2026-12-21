# Development

## Set up

You need **Node 24.15 or later in the 24 line** and Git.

```bash
git clone https://github.com/dirkharrington/wheelofmisfortune.git
cd wheelofmisfortune
npm ci
npm start
```

Open http://localhost:4200. The service worker is off here; use a production build to test offline behaviour.

## Commands

| Command | What it does |
|---|---|
| `npm start` | Development server with live reload |
| `npm run lint` | ESLint, including template accessibility rules |
| `npm run typecheck` | TypeScript for the app, unit tests and e2e tests |
| `npm run test:ci` | Unit tests with the 100% coverage gate, then policy tests |
| `npm run e2e` | Builds the app, then runs Playwright on desktop and phone sizes |
| `npm run build` | Production build in `dist/` |
| `npm run format` | Formats the files with Prettier |

Before the first e2e run, install the browser with `npx playwright install chromium`.

**Try the production build:**

```bash
npm run build
node scripts/serve-dist.mjs 4173
```

Open http://localhost:4173/wheelofmisfortune/.

## Layout

| Path | Contents |
|---|---|
| `src/app/` | The app: `domain/`, `storage/`, `platform/`, `wheel/`, `command-bar/`, and `testing/` for test doubles |
| `src/styles.css` | Theme tokens and every style |
| `src/index.html`, `src/index.prod.html` | Development and production pages; only production has the security policy |
| `e2e/` | Playwright tests |
| `tests/` | Policy tests for assets, styles and build output |
| `scripts/` | Build check, local server, version pinning |
| `contracts/` | Module and storage contracts |
| `docs/` | Decision records and security notes |

## Project rules

- Coverage stays at 100% for `src/app/`, with no inline ignore comments.
- Components have no `styles` or `styleUrl`. All CSS goes in `src/styles.css`.
- Colours exist only as theme tokens in `src/styles.css`.
- Browser APIs are reached only through `PLATFORM`.
- Expected problems return a result; they don't throw.
- Every feature works by keyboard and at 360 px wide, with 44 px touch targets.
- Images, sounds and fonts must be CC0 or public domain, with a row in [ASSETS.md](https://github.com/dirkharrington/wheelofmisfortune/blob/main/ASSETS.md).

CI enforces most of these. The full list is in [CLAUDE.md](https://github.com/dirkharrington/wheelofmisfortune/blob/main/CLAUDE.md).

## Dependencies

`npm ci` installs exactly what `package-lock.json` lists. When npm chooses a version itself, `.npmrc` makes it skip releases less than 7 days old, because bad releases are often caught within days. For an urgent security fix, add `--min-release-age=0` to that one install. Details: [ADR 0001](https://github.com/dirkharrington/wheelofmisfortune/blob/main/docs/adr/0001-stack.md).
