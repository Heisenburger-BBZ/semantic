# semantic-versioning

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

- Chromium-based browsers (Chrome, Edge, Brave, etc.):
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```

### Run Unit Tests with [Vitest](https://vitest.dev/)

```sh
npm run test:unit
```

The unit tests run once and exit; they do not use watch mode.

### Run End-to-End Tests with [Playwright](https://playwright.dev)

```sh
# Install browsers for the first run
npx playwright install

# When testing on CI, must build the project first
npm run build

# Runs the end-to-end tests
npm run test:e2e
# Runs the tests only on Chromium
npm run test:e2e -- --project=chromium
# Runs the tests of a specific file
npm run test:e2e -- tests/example.spec.ts
# Runs the tests in debug mode
npm run test:e2e -- --debug
```

### Lint with [ESLint](https://eslint.org/)

```sh
npm run lint
```

Linting reports issues without automatically fixing files.

## Continuous Integration

The [CI/CD workflow](../.github/workflows/ci.yml) runs on pull requests and pushes to `master`. Unit tests, linting and a Trivy security scan run in parallel. The scan checks all npm lockfiles in this folder, including development dependencies, and fails on HIGH or CRITICAL vulnerabilities, which blocks the build and tagging. Its report appears in the job log, the run summary and the `trivy-report` artifact. Once all three pass, GitHub Actions builds the app and saves `dist` as the `production-build` artifact. Playwright tests that artifact in Chromium, Firefox and WebKit.

Only successful pushes to `master` can publish a version tag. The [tagging script](../scripts/semantic-version-tag.sh) uses the latest commit message: `fix:` or `perf:` increments the patch version, `feat:` the minor version, and a breaking change the major version. Use a Conventional Commit title when squash-merging. Re-running the workflow on an already versioned commit does not create another tag.
