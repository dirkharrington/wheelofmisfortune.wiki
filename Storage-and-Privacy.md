# Storage and privacy

## Privacy

- Your options and saved wheels never leave your device. There is no backend, account, analytics or advertising.
- The app only downloads its own files, from the site it is hosted on. Its [security policy](Security#content-security-policy) blocks connections to anywhere else.
- GitHub Pages hosts the files, so GitHub sees ordinary web requests such as your IP address. See [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## What is saved

There are three local storage entries. The reasoning is in [ADR 0006](https://github.com/dirkharrington/wheelofmisfortune/blob/main/docs/adr/0006-option-model-and-storage.md).

### The current wheel: `wheelofmisfortune:v2`

```json
{
  "options": [{ "label": "pizza", "weight": 2 }, { "label": "tacos", "paused": true }],
  "eliminate": false,
  "history": [{ "label": "tacos", "atMs": 1797890298000 }]
}
```

| Field | Rule | If missing or invalid |
|---|---|---|
| `options` | Up to 24 options whose labels pass the [option rules](Domain-Logic#options). `weight` is 1 to 10; 1 is left out. `paused` is left out unless it is `true` | The six sample chores |
| `eliminate` | `true` or `false` | `false` |
| `history` | Up to 10 entries, newest first; `atMs` is milliseconds since 1970 | Empty |

Each field is checked separately, so a damaged history doesn't lose the options. One bad entry in a list resets that whole list. The formal shape is in [storage-v2.schema.json](https://github.com/dirkharrington/wheelofmisfortune/blob/main/contracts/storage-v2.schema.json) and the reasoning in [ADR 0004](https://github.com/dirkharrington/wheelofmisfortune/blob/main/docs/adr/0004-persistence.md).

### Saved wheels: `wheelofmisfortune:wheels:v2`

```json
{
  "wheels": [
    { "name": "Friday dinner", "options": [{ "label": "pizza", "weight": 2 }, { "label": "tacos" }] }
  ]
}
```

- Up to 10 wheels. Names have 1 to 40 characters, at least one of them visible, and no two are the same ignoring case.
- Each wheel is checked separately, so a damaged one is skipped and the others stay.
- Before every change the app reads this entry again, so two open tabs don't overwrite each other's wheels. If it can't be read, nothing is written.

The formal shape is in [saved-wheels-v2.schema.json](https://github.com/dirkharrington/wheelofmisfortune/blob/main/contracts/saved-wheels-v2.schema.json) and the reasoning in [ADR 0005](https://github.com/dirkharrington/wheelofmisfortune/blob/main/docs/adr/0005-saved-wheels.md).

### Settings: `wheelofmisfortune:settings:v1`

```json
{ "theme": "system" }
```

`theme` is `system`, `light` or `dark`. Settings the app doesn't know are kept, so an older version can't wipe a newer one's. The formal shape is in [settings.schema.json](https://github.com/dirkharrington/wheelofmisfortune/blob/main/contracts/settings.schema.json).

### Data from earlier versions

Before the December 2026 update the entries were `wheelofmisfortune:v1` (which held the theme too) and `wheelofmisfortune:wheels:v1`.

- The app reads an old entry only while the new one doesn't exist. It never changes or deletes it.
- So the old copy stays on your device, including options and wheels you have deleted since. Clearing the site's data removes it. A later release will remove it once the new copy is safely stored.
- An old option called "dishes x2" keeps that name. It doesn't become a weight.

## When storage doesn't work

If the browser blocks storage or it is full, nothing breaks. The app works in memory and forgets changes when the page closes. It doesn't show a warning for the current wheel. Saved wheels need storage, so that panel says when it can't read or save them.

## Shared address

All GitHub Pages project sites on one account share an address, and so share local storage. Another site on `dirkharrington.github.io` could read this app's saved data. This is a recorded, [accepted risk](https://github.com/dirkharrington/wheelofmisfortune/blob/main/docs/security/accepted-risks.md): every site there is the owner's own. Don't put secrets on the wheel.

## Offline copy

The service worker also stores the app's own files in the browser's cache so it can open offline. Clearing site data removes both the cache and the saved state.
