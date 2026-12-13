# AI & Agent Lessons Learned (Egg Timer Site)

This page records what we learned about working with AI and autonomous coding agents while building **Egg, exactly — the collection** (`sumoward/egg-timer-site`).

## How AI & Agents Interacted with a Multi-App Showcase

- **A single `apps.json` source of truth eliminates copy-paste drift:** When showcasing 11 platform targets (some live, some coming soon), putting status and URLs in `apps.json` lets agents update one file and lets `test/` assert that no coming-soon card ships a broken link.
- **Honest status wording needs explicit rules (`AGENTS.md`):** AI agents naturally default to marketing-speak ("Download on the Play Store"). Explicitly encoding current reality (unpacked Chrome extension, build-from-source Android APK, no promised release dates) kept the showcase accurate.
- **Zero-build static assets keep cross-repo updates trivial:** Plain HTML/CSS/JS means promoting a new egg-timer repo from "coming soon" to "available" is a tiny, reviewable diff.

## Verification Boundaries

- **Automated JSON/link tests vs. visual layout:** Schema validation and link checks run in Node CI, while responsive card grids and mobile readability benefit from a quick browser pass.

## Practical Takeaways

- **Back every multi-project showcase with a JSON manifest + schema test:** Catch broken URLs and invalid statuses automatically.
- **Never link unbuilt repos as live downloads:** Mark planned items clearly as coming soon until they actually ship.
- **Reuse shared timer logic cleanly:** Keeping `timer.js` standalone makes interactive demos effortless.
