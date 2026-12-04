**English** | [日本語](README.ja.md)

# Quick Flag

Adds one-click buttons to mark items as positive or negative, separate from the star rating. Handy for sorting through large batches of AI-generated images.

![The right panel with the Pick and Reject buttons over the preview](docs/screenshot.webp)

## What it does

- Shows 👍 Pick and 👎 Reject buttons on the preview in the right panel and in the viewer
- Lets you find flagged items with `eval:positive` and `eval:negative`
- Lets you change the button labels, icons, and position

## How to use

1. Select an item. The buttons appear in a corner of the preview in the right panel.
2. Click 👍 Pick or 👎 Reject. Click the same button again to clear the flag.
3. Search for `eval:positive` or `eval:negative` to list flagged items. In the search suggestions, `eval:` is under `ext:`.

## Settings

Change these under Settings → Extension → Quick Flag.

| Setting | What it controls | Default |
|---|---|---|
| Position | The corner of the preview where the buttons appear | Bottom right |
| Show in the viewer too | Shows the buttons in the viewer as well | On |
| Show the positive button | Shows the positive button | On |
| Positive label (leave blank to show only the icon) | The positive button's text | `Pick` |
| Positive icon (1–2 emoji) | The positive button's icon | 👍 |
| Show the negative button | Shows the negative button | On |
| Negative label (leave blank to show only the icon) | The negative button's text | `Reject` |
| Negative icon (1–2 emoji) | The negative button's icon | 👎 |

## Good to know

- The flag is separate from the star rating. Changing one does not change the other.
- Changes to the settings show up right away.
- This extension is not bundled with WhiteCanvas. Install it from Browse in the Extension panel.

## Source

Start with `manifest.json` and `plugins/main.js`.
