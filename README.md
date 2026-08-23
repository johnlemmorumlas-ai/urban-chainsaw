# Ledger — Training Log (single-file build)

This is the same app as before, just packed down to **6 files** instead of 20+,
so it's actually manageable to upload from a phone.

```
index.html              ← everything: markup, CSS, and all the JS, inlined
manifest.json            ← PWA metadata (install prompt, app icon, colors)
service-worker.js        ← offline caching (must stay a separate file)
icon-192.png
icon-512.png
icon-512-maskable.png
```

## Why these 3 files can't also be merged into index.html

- **service-worker.js** has to be its own file — browsers require a service
  worker to be registered from a real, separately-fetchable URL for offline
  caching to work reliably. It can't be inlined into the page that registers it.
- **manifest.json** is a small JSON file browsers fetch to know your app's
  name/icon/colors when you "Add to Home Screen." It's technically possible
  to inline it as a data URI, but real-world Android/iOS install support for
  that is inconsistent, so it stays a plain file.
- **The 3 PNG icons** are binary image data — they can't be pasted as text
  into an HTML file (well, they *could* be base64-encoded and inlined, but
  that would roughly double the file size for no real benefit here).

Everything else — every screen, the storage layer, the styling — lives
inside `index.html` as inline `<style>` and `<script>` tags.

## Uploading to GitHub from your phone

1. Create a new repository on GitHub (any name, Public is fine).
2. Open the repo in your **phone's browser** (not the GitHub app — the
   browser's file upload tool works better for this).
3. Tap **Add file → Upload files**.
4. Select all 6 files above at once from wherever you saved them, and hit
   **Commit changes**. Since none of them are inside a subfolder, this is
   one single upload — no path typing, no subfolders to fix afterward.
5. Go to **Settings → Pages**, set Branch to `main` / `(root)`, and Save.
   Your live app will be at `https://<your-username>.github.io/<repo-name>/`
   within a minute or two.

## Local testing

Any static file server works, e.g. from a terminal in this folder:

```
python3 -m http.server 8000
```

then open `http://localhost:8000/index.html`. Note that opening the file
directly (`file://...`) will NOT let the service worker or storage behave
correctly — it needs to be served over `http://` or `https://`.

## Updating the app later

If you edit `index.html` (or any file) after deploying, bump
`CACHE_VERSION` in `service-worker.js` (e.g. `"v1"` → `"v2"`) so returning
visitors actually get the new version instead of a cached old one.

## How your data is stored

Nothing here calls Claude, an AI API, or any server. All workout data lives
in **IndexedDB**, entirely on your device. Use **Settings → Export Backup**
regularly — that JSON file is your only way to move data to a new device or
recover from clearing browser storage.
