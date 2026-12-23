# Design and accessibility

## Layout

Desktop (1024 px and wider) is the main layout, with the wheel beside the panels. On a short window the wheel shrinks, so that the result stays in sight. On phones the wheel sits above them. The presenter view hides the panels and shows the wheel and result large. It works down to 360 px without sideways scrolling, and every control is at least 44 px.

## Theme tokens

All colours, spacing and type are CSS custom properties in [src/styles.css](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/styles.css). `data-theme` on the app element switches between light and dark.

| Token | Light | Dark | Used for |
|---|---|---|---|
| `--wom-bg` | `#f6f3ee` | `#15120f` | Page background |
| `--wom-surface` | `#ffffff` | `#221d18` | Panels |
| `--wom-text` | `#1f1b16` | `#f3ede4` | Text |
| `--wom-text-muted` | `#5c554c` | `#b8ad9f` | Secondary text |
| `--wom-accent` | `#9b2226` | `#f08a7e` | Main button and highlights |
| `--wom-focus` | `#1d4e89` | `#8fb8ff` | Focus outline |

The eight slice colours, `--wom-slice-0` to `--wom-slice-7`, are the same in both themes and carry white labels.

## Accessibility

- **Keyboard:** every action works without a mouse. See [shortcuts](User-Guide#keyboard-shortcuts).
- **Screen readers:** the wheel is announced as an image that lists its options and their weights. Results and option-bar messages are read out when they change.
- **Motion:** with reduced motion set, the wheel doesn't animate and there is no confetti.
- **Sound:** off until turned on. It never says anything that isn't also on the screen.
- **Colour:** slice labels meet WCAG AA contrast, and every option is also listed as text.
- **Focus:** when a button you pressed disappears, focus moves to Undo or back to the row, never to the page, where <kbd>Space</kbd> would spin. During a spin it waits beside **Skip**, not on it, so that a second press doesn't skip.
- **Questions:** when an import preview or a shared wheel appears, focus moves to its heading.
- **Checks:** axe runs on the main page states, among them an open edit with an error, a paused option, Undo showing, an empty wheel, an import preview and a shared wheel's offer. Lint rules cover the templates.
