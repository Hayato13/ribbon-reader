# Ribbon Reader

An EPUB reader for your phone that can read books aloud with the phone's built-in voice, or play a matching audiobook (MP3 or M4B) in sync with the page. Saves your place, works offline.

**Open it:** https://hayato13.github.io/ribbon-reader/

On iPhone: open the link in Safari, tap Share › Add to Home Screen, then open it from the home-screen icon.

- Books, bookmarks and reading positions are stored only on your device (IndexedDB / localStorage). Nothing is uploaded.
- DRM-free EPUBs only.
- Offline: a service worker (`sw.js`) caches the app after the first visit. Bump `VERSION` in `sw.js` whenever any file changes so phones pick up the update.
