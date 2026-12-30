# Age Calculator

Small installable web app that calculates an exact age.

## Stack
Plain HTML, CSS and JavaScript in `index.html`, with `manifest.json` and `service-worker.js` for installing and offline use. No build step and no packages.

## Commands
- `npx serve .`: runs it locally. The service worker needs a web server, so opening the file directly isn't enough to test offline use.
- There are no automated tests.

## Gotchas
- The service worker always serves the saved copy first, and the cache name never changes. After changing `index.html`, rename the cache in `service-worker.js`, or returning visitors keep the old version.
- `test` is a leftover file that contains only the word "test".

## Current focus
Not set.
