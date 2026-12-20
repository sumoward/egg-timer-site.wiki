# AI Lessons Learned — Egg, exactly — The Collection

## A plausible download label isn't an artifact

[Devin Review on PR #1](https://github.com/sumoward/egg-timer-site/pull/1) found that the Android download action had no public APK behind it. The agent changed the card to link to the source and describe building an APK. Review also caught the timer stealing keyboard focus at completion; the fix only moves focus if the control being hidden actually held it.

## Catalogue validation cannot prove publication

On [PR #14](https://github.com/sumoward/egg-timer-site/pull/14), the build passed with eleven available cards while review flagged five destinations whose code was still in open PRs at review time. The destination default branches now have those implementations. The lesson is to check what visitors can fetch, not just whether `apps.json` passes validation. Keep an honest icon placeholder when there is no real device capture.

The original run checked Chromium at desktop and emulated phone widths and with JavaScript off. It did not cover physical devices, other browsers or installing all linked apps. Deploying the site also required the repository owner to set the Pages source to GitHub Actions; successful PR checks did not publish it.
