# Couch to 5K timer

A Couch to 5K interval timer, published with GitHub Pages at https://aerokinesis.github.io/couch-to-5k/.
The whole app is one file, `index.html`. Pushing to `main` redeploys the site in about a minute.

## Alex's setup

- Browser: Google Chrome (not Safari). Give Chrome steps, e.g. for adding the timer to the home screen.
- Editor: VS Code.
- Computer: Windows. Terminal: Git Bash. Give commands that work in Git Bash.
- Phone: Samsung Galaxy S25 Ultra (Android), using Chrome. This is where the timer is used while running.

## Installable app (PWA)

- `manifest.webmanifest`, the icons and `sw.js` make the site installable from Chrome on Android and usable offline.
- `sw.js` serves cached files first and refreshes them in the background, so a change shows up on the second open after a push. Bump `CACHE` in `sw.js` when adding or renaming files.
