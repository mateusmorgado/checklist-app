# ChecklistPro

A small checklist app for your phone. You set up checklists ahead of time (packing, leaving the house, a pre-flight routine), then run one when you need it and tick the items off. It isn't a to-do list or a habit tracker.

Live: https://checklist-app-topaz-six.vercel.app

## Running it

Everything is in `index.html`: plain React loaded from a CDN, no build step. Serve the folder and open it in a browser:

```
python3 -m http.server 8000
```

Then go to http://localhost:8000. Checklists are stored in the browser's `localStorage`, so there is no backend to set up. It can be installed as a web app and works offline once loaded.

## What's in the repo

- `index.html` is the whole app.
- `manifest*.webmanifest`, `sw.js`, `icons/` make it installable and work offline.
- `api/` holds a Vercel function for the voice Quick list, which is switched off for now.
- `wip/` has drafts and research that aren't in the app yet.

## More detail

The full feature list, settings, setup notes and ideas are in [README.internal.md](README.internal.md).
