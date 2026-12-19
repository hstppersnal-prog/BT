# BoardTopper OS — flat GitHub Pages edition

This edition intentionally keeps every runtime file in the repository root. It is designed for GitHub web upload, where selecting files can flatten folders.

## Deploy

1. Extract `BoardsOS-flat-fixed.zip`.
2. In your GitHub repository, replace the old `index.html`, `app.js`, `manifest.json`, and `sw.js` with the files from this package. Keep the root `syllabus.js` and PNG icons from this package too.
3. Commit to `main`.
4. Open Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.
5. Wait two minutes, then hard-refresh the site.

No `data/` or `icons/` folders are required in this edition. The localStorage key is unchanged, so this path fix does not erase existing app data. Do not clear site data.

## Verify

These paths must work on your deployed site:

- `/syllabus.js` — displays JavaScript
- `/app.js` — displays JavaScript
- `/icon-192.png` — displays an image
- `/` — opens BoardTopper OS

The app remains offline-capable after its first successful load. Browser notifications can fail when closed; use Profile/Settings → Export calendar (.ics). A web app cannot block other apps; use OS Focus/Screen Time controls.
