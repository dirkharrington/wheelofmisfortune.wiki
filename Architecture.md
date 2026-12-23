# Architecture

The app is a set of static files. Everything runs in the browser, and all state lives in two stores: one for the current wheel, one for the saved wheels.

![Class diagram: components use WheelStore, which uses pure domain modules and the Platform interface](diagrams/class-1-overview.png)

The diagram shows the app before saved wheels were added; the table below is current.

Full detail: [class diagrams](Class-Diagrams) and [sequence diagrams](Sequence-Diagrams).

## The parts

| Part | Files | Job |
|---|---|---|
| Components | [app.ts](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/app/app.ts), [wheel/wheel.ts](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/app/wheel/wheel.ts), [command-bar/](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/app/command-bar/command-bar.ts), [saved-wheels/](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/app/saved-wheels/saved-wheels.ts) | Show state and pass user actions to the store. [label-fit.ts](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/app/wheel/label-fit.ts) sizes the wheel's labels |
| Saved wheels store | [saved-wheels.store.ts](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/app/saved-wheels/saved-wheels.store.ts) | Save, load, replace and delete wheels, with one step of undo. Changes the current wheel only through `WheelStore` |
| Wheel store | [wheel/wheel.store.ts](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/app/wheel/wheel.store.ts) | Hold all wheel state as signals, make every change, save it |
| Domain | [options.ts](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/app/domain/options.ts), [saved-wheel.ts](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/app/domain/saved-wheel.ts), [random.ts](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/app/domain/random.ts), [wheel-geometry.ts](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/app/domain/wheel-geometry.ts) | Pure functions: label and name rules, the random draw, the drawing maths |
| Storage | [persisted-state.ts](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/app/storage/persisted-state.ts), [wheels-storage.ts](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/app/storage/wheels-storage.ts) | Read, check and write the two saved entries |
| Platform | [platform.ts](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/app/platform/platform.ts) | The only way to reach a browser API |
| Input guards | [repeat-click.ts](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/app/repeat-click.ts), [ignore-key-repeat.ts](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/app/ignore-key-repeat.ts) | Ignore the second click of a double-click, and a held Enter, where they could act on something that has just moved or changed |
| Styles | [styles.css](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/styles.css) | Every style and theme token |

## The rules that shape it

1. **State changes in one place.** Components read signals and call store methods. Each store saves its own changes.
2. **Domain code is pure.** It never touches the browser. Randomness and storage are passed in.
3. **Browser APIs go through `Platform`.** Only `createBrowserPlatform` reads real globals, so tests swap in `FakePlatform` and control time and chance.
4. **Expected problems don't throw.** Bad input returns a result with an error code. Blocked storage means the app runs in memory.
5. **Components have no styles.** Angular would add them as inline `<style>` elements, which the [security policy](Security#content-security-policy) blocks.

## How data flows

1. The user acts, for example by pressing Space.
2. A component calls a store method such as `spin()`.
3. The store asks the domain functions for the outcome and updates its signals.
4. Angular redraws the parts that read those signals.
5. When the change is complete, the store saves to local storage. A spin saves when the wheel stops.

## State of the current wheel

| Signal | Meaning | Saved? |
|---|---|---|
| `options` | Labels on the wheel, in order | Yes |
| `eliminate` | Misfortune mode | Yes |
| `history` | Last 10 winners, newest first | Yes |
| `theme` | `system`, `light` or `dark` | Yes |
| `rotation` | Total degrees turned since the page loaded | No |
| `spinDurationMs` | Length of the current turn: 4200, or 0 with reduced motion | No |
| `spinning` | A spin is in progress | No |
| `result` | The last winner shown | No |
| `canSpin` | Computed: not spinning, and at least 2 options | No |

The public surface of each module is fixed in [contracts/modules.md](https://github.com/dirkharrington/wheelofmisfortune/blob/main/contracts/modules.md). Changing it is a contract change.
