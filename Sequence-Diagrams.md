# Sequence diagrams

What happens, in order, for each main flow. The diagrams match the code at commit [`3726535`](https://github.com/dirkharrington/wheelofmisfortune/commit/3726535dd63cb5fbfd68aefe336df486a4abf809).

**Edit them:** download [sequence-diagrams.drawio](diagrams/sequence-diagrams.drawio) and open it at [app.diagrams.net](https://app.diagrams.net) or in the draw.io desktop app. Each diagram is a page in the file.

Solid arrows are calls, dashed arrows are returns. Boxes marked `alt`, `opt`, `loop` and `break` show choices, optional steps, repeats and early exits.

**Jump to:** [Start-up](#1-start-up) · [Add options](#2-add-options) · [Spin](#3-spin-the-wheel) · [Remove and clear](#4-remove-clear-and-misfortune-mode) · [Theme](#5-change-the-theme) · [Keyboard](#6-keyboard-shortcuts) · [Saved state](#7-read-and-write-saved-state) · [Offline](#8-offline-use-and-updates) · [Build and deploy](#9-from-pull-request-to-live-site)

## 1. Start-up

Creating the store reads the saved state, so the first wheel drawn is already the user's own.

![Sequence 1: start-up, from bootstrapApplication to the first drawn wheel](diagrams/sequence-1-start-up.png)

## 2. Add options

The preview while typing and the real add use the same `parseOptions` function, so they give the same answer about the text.

![Sequence 2: typing options, live feedback, then adding them](diagrams/sequence-2-add-options.png)

## 3. Spin the wheel

The winner is known before the wheel moves. The history entry and the save happen when the timer fires.

![Sequence 3: drawing the winner, turning the wheel, then finishing the spin](diagrams/sequence-3-spin.png)

## 4. Remove, clear and misfortune mode

Changes to the options are ignored during a spin. History and misfortune mode can change at any time.

![Sequence 4: removing an option, clearing all, clearing history, switching misfortune mode](diagrams/sequence-4-remove-and-clear.png)

## 5. Change the theme

![Sequence 5: picking a theme, or the device changing its colour scheme](diagrams/sequence-5-theme.png)

## 6. Keyboard shortcuts

![Sequence 6: Space spins, slash focuses the option bar, Escape clears it](diagrams/sequence-6-keyboard.png)

## 7. Read and write saved state

![Sequence 7: reading saved state with fallbacks, and writing it after changes](diagrams/sequence-7-saved-state.png)

## 8. Offline use and updates

The service worker runs only in the production build.

![Sequence 8: first visit, later visits from the cache, and background updates](diagrams/sequence-8-offline-and-updates.png)

## 9. From pull request to live site

More in [CI and deployment](CI-and-Deployment).

![Sequence 9: checks on a pull request, then checks, build and deploy on main](diagrams/sequence-9-build-and-deploy.png)
