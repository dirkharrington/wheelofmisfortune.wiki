# Decisions

Architecture decision records (ADRs) say what was chosen and why. All five are accepted.

| ADR | Decision | Why |
|---|---|---|
| [0001: Stack](https://github.com/dirkharrington/wheelofmisfortune/blob/main/docs/adr/0001-stack.md) | Angular 22, TypeScript 6, Vitest, Playwright, Node 24 | The versions that support each other, with strict checks |
| [0002: Styles and CSP](https://github.com/dirkharrington/wheelofmisfortune/blob/main/docs/adr/0002-styles-and-csp.md) | One global stylesheet; components carry no styles | Keeps the security policy free of `unsafe-inline` on static hosting |
| [0003: Fair spins](https://github.com/dirkharrington/wheelofmisfortune/blob/main/docs/adr/0003-fair-spins.md) | Draw the winner first, without bias, then animate to it | People must be able to trust the result |
| [0004: Persistence](https://github.com/dirkharrington/wheelofmisfortune/blob/main/docs/adr/0004-persistence.md) | One local storage key, checked field by field | A damaged value never breaks the app |
| [0005: Saved wheels](https://github.com/dirkharrington/wheelofmisfortune/blob/main/docs/adr/0005-saved-wheels.md) | A second local storage key, read again before every change | Wheels saved in another tab are kept, and a damaged wheel doesn't take the others with it |

**Write a new ADR** when a change affects the stack, the saved data, the security policy or a rule in `CLAUDE.md`. Copy the shape of an existing one: status, context, decision, consequences. A breaking change to the saved data also needs a new storage key and a migration.
