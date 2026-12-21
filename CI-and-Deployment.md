# CI and deployment

![Sequence 9: checks on a pull request, then checks, build and deploy on main](diagrams/sequence-9-build-and-deploy.png)

## Workflows

| Workflow | Runs on | Does |
|---|---|---|
| [ci.yml](https://github.com/dirkharrington/wheelofmisfortune/blob/main/.github/workflows/ci.yml) | Pull requests, and called by `pages.yml` | Audits, lint, format, types, build, unit and policy tests, e2e |
| [team-gates.yml](https://github.com/dirkharrington/wheelofmisfortune/blob/main/.github/workflows/team-gates.yml) | Pull requests, and called by `pages.yml` | zizmor, semgrep, gitleaks, osv-scanner, trivy |
| [pages.yml](https://github.com/dirkharrington/wheelofmisfortune/blob/main/.github/workflows/pages.yml) | Push to `main`, or started by hand | Runs both of the above, then builds, checks and deploys |

A deploy runs only if every CI job and security gate passes on `main`.

## Before the site is published

[check-dist.mjs](https://github.com/dirkharrington/wheelofmisfortune/blob/main/scripts/check-dist.mjs) reads the built files and stops the deploy if:

- the security policy is missing, isn't first in `<head>`, or differs from the documented one
- the page has inline scripts, inline styles or event handler attributes
- the page loads anything from another site
- a source map or a required file is wrong: maps must be absent, and the manifest and service worker present

## Supply chain

- Actions are pinned to full commit SHAs, and workflows get only the permissions they need. Only the deploy job can publish.
- Packages install from the lockfile with install scripts turned off, and their registry signatures are checked.
- CI looks up the newest Node 24 that `setup-node` offers on each run, and falls back to the runner's cached Node 24.
- Dependabot checks npm and Actions weekly and waits at least 7 days after a release. It only opens pull requests; a person reviews and merges them.

## When something fails

| Failure | Look at |
|---|---|
| Unit tests pass but the job fails | The coverage table: something in `src/app/` isn't covered |
| Format check | Run `npm run format` and commit |
| E2E | The `playwright-report` artifact on the run, which includes traces |
| Build-output gate | The `check-dist:` lines in the log |
| osv-scanner or `npm audit` | A dependency has a known vulnerability; update it |

**Undo a bad release:** revert its merge commit in a pull request and merge that. The site redeploys from `main`.
