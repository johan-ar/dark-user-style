# Dark User Style

Custom dark mode CSS that fixes unstyled pages — those that don't implement `prefers-color-scheme: dark` — giving them a consistent dark background, readable text, and styled form controls.

## Files

| File | Browser |
|------|---------|
| `userStyle.css` | Chrome / Arc (extension) |
| `safari.css` | Safari / Firefox (user stylesheet) |

---

## Chrome / Arc

Loads via a Manifest V3 extension that injects `userStyle.css` into every page at `document_start`.

### Install

1. Open `chrome://extensions` (or `arc://extensions`)
2. Enable **Developer mode**
3. Click **Load unpacked** and select this folder
4. Done — the style is applied to all pages automatically

### What it does

- Sets `color-scheme: dark light` globally
- Styles `input`, `button`, `textarea`, `select` with a dark background and subtle border
- Rounds `iframe` borders
- Uses `accent-color` from Arc's theme variable when available

---

## Safari

Safari supports a custom stylesheet applied to every page.

### Install

1. Open **Safari → Settings → Advanced**
2. Under **Style sheet**, click **Other…** and select `safari.css`

### What it does (inside `prefers-color-scheme: dark`)

- Sets page background to `#26261f` and text to white
- Styles form controls (input, button, textarea, select) with a dark background and no border
- Colors links: blue (`#4199f8`) for unvisited, purple (`#9941f8`) for visited
- Fixes autofill backgrounds that browsers override with white
- Styles `progress`, `iframe`, `fieldset`, and `hr`

---

## Firefox

Firefox supports user stylesheets via `userContent.css`.

### Install

1. Open `about:support` → click **Open Profile Folder**
2. Create a `chrome/` folder if it doesn't exist
3. Copy `safari.css` into it and rename it to `userContent.css`
4. Open `about:config` and set `toolkit.legacyUserProfileCustomizations.stylesheets` → `true`
5. Restart Firefox
