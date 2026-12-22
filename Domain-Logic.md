# Domain logic

Four modules of pure functions in [src/app/domain/](https://github.com/dirkharrington/wheelofmisfortune/tree/main/src/app/domain).

## Fair spins

Decision record: [ADR 0003](https://github.com/dirkharrington/wheelofmisfortune/blob/main/docs/adr/0003-fair-spins.md). Flow: [sequence 3](Sequence-Diagrams#3-spin-the-wheel).

1. **Draw the winner.** `randomIndex(n)` takes a 32-bit value from `crypto.getRandomValues`. Values at or above the largest multiple of `n` below 2³² are thrown away and drawn again. The remainder after dividing by `n` is the winner.
2. **Pick a landing point.** A second draw moves the pointer up to 40% of a slice either side of its centre, so spins don't all stop in the middle.
3. **Work out the turn.** `targetRotation` adds 5 full turns, then stops with the winner under the pointer.
4. **Animate.** A CSS transition turns the wheel to that angle.

**Why throw values away?** 2³² isn't a multiple of most numbers. For 6 options, 4,294,967,296 leaves a remainder of 4, so taking the remainder directly would make options 1 to 4 very slightly more likely. Rejecting the top 4 values removes that bias.

`indexAtPointer` works out which slice is under the pointer for any rotation. A unit test uses it to check that the wheel stops on the drawn winner for every wheel size from 2 to 24.

## Options

`normalizeLabel` cleans each label before anything else:

1. Turn control characters into spaces.
2. Remove invisible text-direction characters, which could make a label display differently from what it says.
3. Reduce runs of spaces to one, and trim the ends.
4. Put the text in Unicode NFC form, so accented letters compare the same however they were typed. This goes last, because removing a character can bring a letter and its accent together.

`parseOptions` then checks, in this order:

| Check | Error code |
|---|---|
| Whole input is 400 UTF-16 code units or fewer | `input-too-long` |
| At least one part is not blank | `empty` |
| Each label is 40 code points or fewer | `label-too-long` |
| No duplicates, ignoring case | `duplicate` |
| 24 options or fewer in total | `too-many` |

It adds all the options or none. The store adds one more error, `spinning`. Length is counted in code points, so most emoji count as one character; some combined emoji count as several.

## Saved wheel names

`checkSave` cleans a name the same way, then checks in this order:

| Check | Error code |
|---|---|
| At least one visible character | `empty-name` |
| 40 code points or fewer | `name-too-long` |
| The wheel has an option | `no-options` |
| Fewer than 10 wheels, unless the name replaces one | `full` |

Input over 400 UTF-16 code units is `name-too-long` before any cleaning. Unlike options, names can contain commas.

## Wheel geometry

- Angles are in degrees, clockwise from 12 o'clock. The SVG drawing area runs from -100 to 100 and the wheel's radius is 96.
- `buildSlices` makes one slice per option. A single option is drawn as a full circle, with its label below the hub. The wheel component turns that label back by the wheel's own rotation, so it stays level even when misfortune mode has left it on a wheel that has turned.
- With two or more options, labels run along the slice and are turned so they never read upside down. On the wheel they are cut to 16 characters; the option list shows them in full.
- `labelFontSize` sets the largest label size for the number of options. Then [label-fit.ts](https://github.com/dirkharrington/wheelofmisfortune/blob/main/src/app/wheel/label-fit.ts), a helper beside the wheel component, shrinks long labels so they stay between the hub and the rim. Labels on one wheel can therefore differ in size.
- That helper estimates each label's width by adding up its characters. The widths come from a table measured in Chrome on macOS, with some room to spare because every device has its own system font. Accents count as nothing, but vowel signs that sit beside their letter, as in Hindi or Tamil, do count.
- The estimate leans towards too wide, so some labels are smaller than they could be. A label can still pass the rim in rare cases: on a device with an unusually wide font, or with some repeated letter and vowel sign pairs in Telugu, Kannada and Malayalam.
- To change the table, edit `WIDTHS` in that file. The first matching row wins, so specific rows go above general ones. The e2e layout test measures the drawn labels.
- Eight slice colours repeat. If the last slice would match the first, it takes the second colour instead, because those two slices touch.
