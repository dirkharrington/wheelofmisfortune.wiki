# Security

The baseline is **OWASP ASVS 4.0.3 Level 1**. The app has no accounts, no server and no secrets, so the main risks are injected script and a compromised dependency.

## Content security policy

The production page carries a strict policy that starts from "block everything" and allows only the app's own files. It has no `unsafe-inline` and no `unsafe-eval`.

GitHub Pages can't send custom headers, so the policy is a `<meta>` element, placed first in the page. Two limits follow: it can't stop other sites from framing the app, and it can't use per-request nonces. That is why [all styles live in one file](https://github.com/dirkharrington/wheelofmisfortune/blob/main/docs/adr/0002-styles-and-csp.md).

The exact policy, and the reason for each part, is in [csp.md](https://github.com/dirkharrington/wheelofmisfortune/blob/main/docs/security/csp.md). A test and the build check both fail if the page and that document differ.

### Trusted Types

Browsers that support Trusted Types refuse plain text in the usual places where it could run as script or be parsed as HTML, such as `innerHTML` or a script's address. `import()` isn't covered; the policy limits it to the app's own origin. Only two policies may create trusted values: Angular's own, and [one for the service worker](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/app/platform/service-worker-script.ts) that always answers `ngsw-worker.js`. Other browsers ignore the rule.

## Handling input

- Labels are cleaned, limited in length and checked before use. See [option rules](Domain-Logic#options).
- Angular escapes everything it displays. A policy test fails if code bypasses that.
- Saved data is treated as untrusted and checked on every load.

## Automated checks

| Check | Finds |
|---|---|
| semgrep | Insecure code patterns |
| gitleaks | Secrets, across the whole Git history |
| osv-scanner, trivy, `npm audit` | Known vulnerabilities in dependencies |
| zizmor | Unsafe workflow settings |
| Registry signatures | Tampered packages |
| Hidden-character test | Text-direction characters that disguise code (Trojan Source) |
| Live-site check | A live file that differs from the checked build |
| Dependabot alerts | Vulnerabilities published after a merge |

## Accepted risks

Listed with an owner and a point to revisit them in [accepted-risks.md](https://github.com/dirkharrington/wheelofmisfortune/blob/main/docs/security/accepted-risks.md). There are two:

- **Shared address:** other Pages sites on the same account can read this app's saved data. See [shared address](Storage-and-Privacy#shared-address).
- **Framing:** any site can show the app in a frame and try to trick a visitor into clicking it, because GitHub Pages can't send the header that prevents it. The app has no accounts, so a tricked click could at most change or clear what the app has saved in that browser.

## Report a vulnerability

Report it privately: open the [private report form](https://github.com/dirkharrington/wheelofmisfortune/security/advisories/new), or choose **Report a vulnerability** on the repository's [Security tab](https://github.com/dirkharrington/wheelofmisfortune/security). You need a GitHub account. Only you and the maintainer can see the report.

Please don't put details in a public issue. Say what you found, how to reproduce it, and which browser you used.
