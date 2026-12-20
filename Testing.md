# Testing

`npm test` runs five preview tests for shared presets, delayed ticks, pausing, manual bath and pausing exactly at expiry. `npm run check` checks JavaScript syntax and builds the catalogue, validating its data and referenced screenshots. A valid URL in the catalogue does not guarantee the destination is ready to use.

[PR #1](https://github.com/sumoward/egg-timer-site/pull/1) records Chromium checks on desktop, 390px/360px emulation and 200% zoom, plus keyboard focus, no-JavaScript content, screenshot proportions, links and manual bath completion. It did not retest other browsers, physical devices or installation of the linked apps.

[PR #14](https://github.com/sumoward/egg-timer-site/pull/14) checked that the catalogue built with eleven available apps, zero coming soon; that count was not an end-to-end check of all eleven apps.
