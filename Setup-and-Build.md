# Setup and Build

Use Node.js 22+ and Python 3, with no dependency installation.

```sh
npm test
npm run check
npm start
```

`npm run check` checks JavaScript syntax and builds `dist/`; `npm run build` builds only. Preview at http://localhost:4173.

The Pages workflow tests and builds pull requests, uploads `dist/`, and deploys on eligible `main` runs. Configure **Settings → Pages → Build and deployment → GitHub Actions**. The deployment is https://sumoward.github.io/egg-timer-site/. Assets use relative paths for project hosting.
