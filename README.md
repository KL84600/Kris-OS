# KT OS

A lightweight browser-based desktop environment built with HTML, CSS, and vanilla JavaScript.

## Run locally
Open `index.html` in a modern browser. For update checking to work, serve the folder over HTTP or publish it with GitHub Pages. Opening directly as a `file://` URL disables update checks.

## Publish with GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html`, `style.css`, `script.js`, and `version.json` to the repository root.
3. In repository Settings → Pages, choose the branch and root folder.
4. Open the published Pages URL.

## Updating
Change `BUILD_VERSION` in `script.js`, the `version` field in `version.json`, and the `?v=` values in `index.html` whenever you publish a new build. Use a version such as `2026-12-01.2`.

## Compatibility notes
- File picking uses standard browser file inputs and requires the user's action.
- Files are held in memory for the current session; the browser does not gain unrestricted access to the device's folders.
- Saving text creates a user-initiated download.
- PDF display uses the browser's built-in PDF support.
- Game links open in a new browser tab and may be subject to school pop-up policies.
- Brightness is an interface visual adjustment, not hardware brightness control.
- The terminal is intentionally a safe, simulated command interface, not a system shell.
- The App Store is a catalog/launcher for included apps, not a remote code installer.

This project is a web app, not a replacement for Windows or ChromeOS.
