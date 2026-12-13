# Overview and Setup

## Repository Layout

- `apps.json` — Structured catalog of every app in the egg timer series (status, platform, links)
- `index.html`, `styles.css`, `site.js` — Responsive static showcase rendering from `apps.json`
- `timer.js` — Embedded interactive egg timer logic
- `assets/`, `scripts/`, `test/` — Visual assets, helper scripts, and automated tests

## Running Locally

```bash
python3 -m http.server 8000
```

Run automated checks with `npm test`.
