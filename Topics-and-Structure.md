# Topics and Structure

`apps.json` lists apps in series order with status, destination, install copy and capture metadata. `scripts/build.mjs` validates those fields and screenshot references and inserts cards and counts into `index.html`, generating ordinary HTML in `dist/`. The cards and cooking directions work without JavaScript. `styles.css` handles responsive layout; `assets/` holds captures, font files and notices. The iOS and Wear OS cards intentionally use icon placeholders, not fabricated screenshots.

`timer.js` implements the preview state machine. `site.js` binds it to the optional on-page controls. Its deadline-based preview is separate from the linked apps and does not own any background alarm.
