# Shrink to Post

A single-file web app for resizing images and converting them to WebP, so they're small enough to post on size-limited platforms (forums, chat apps, social media, etc.).

Runs entirely in your browser. Nothing is uploaded. Works offline. The whole app is one `shrink-to-post.html` file — save it and you own it forever.



Generated and human-reviewed by [Al Sweigart](https://inventwithpython.com).

## Features

- **Drag & drop, click, or paste** (Ctrl/Cmd+V) one or many images at once.
- **Proportional resize** — set a max width, a max height, or both. The image scales to fit within whichever constraint is tighter, never stretched.
- **WebP output** with an adjustable quality slider (1–100).
- **Side-by-side gallery** to compare each original with its resized version. Switch images with the ← / → keyboard keys, on-screen buttons, or a horizontal swipe on mobile.
- **Per-image stats**: original vs. resized dimensions, file sizes, and percentage savings.
- **Download individually** or **Download all** at once.
- **No dependencies, no build step, no server, no tracking.**

## Usage

1. Open `shrink-to-post.html` in any modern browser (Chrome, Firefox, Safari, Edge).
2. Enter a max width and/or max height in pixels. At least one is required.
3. Optionally adjust the WebP quality (default: 85).
4. Add images via drag-and-drop, the file picker, or paste from clipboard.
5. Click **Download** on each card, or **Download all** for everything at once.
6. Click **View** on a card (or **Open gallery** in the toolbar) to compare originals and resized versions side by side.

### Resize rule

- If only **max width** is set: scale so width equals that value.
- If only **max height** is set: scale so height equals that value.
- If **both** are set: scale so the image fits within both — uses the smaller scale factor, so the result never exceeds either limit.
- Images smaller than the constraints are left at their original size.

### Gallery controls

| Action | Desktop | Mobile |
| --- | --- | --- |
| Next / previous image | `→` / `←` arrow keys, or the on-screen buttons | Swipe left/right, or tap the on-screen buttons |
| Close | `Esc` or the `×` button | Tap the `×` button |

## Saving the app for offline use

The app is a single self-contained HTML file. To use it offline:

1. Right-click `shrink-to-post.html` → **Save As…** (or download it from wherever you got it).
2. Save it anywhere on your computer or phone.
3. Open it in your browser any time, no internet needed.

## Privacy

All processing happens client-side in your browser using the standard `<canvas>` API. Images never leave your device. There are no analytics, trackers, network requests, or external assets of any kind.

## Browser support

Any modern browser that supports `canvas.toBlob('image/webp', …)`. That covers all current versions of Chrome, Firefox, Edge, Safari, and most mobile browsers.
