om># cue-project

Vue 3 + Vite starter template, preconfigured with TypeScript, Tailwind CSS, and a testing/linting toolchain.

## What it does

This is a scaffolded single-page app entry point (`src/main.ts` mounts `App.vue` into `#app`) built on Vite's Vue + TypeScript template. It ships with Tailwind CSS wired in via the Vite plugin, Vue DevTools support in development, and a Vitest + jsdom + Testing Library setup for component tests (`src/tests/app.test.ts`). Linting combines ESLint (with the Vue and TypeScript configs) and oxlint, formatted with Prettier, and a Husky pre-commit hook runs lint-staged before each commit.

## Tech stack

- **Framework:** Vue 3, Vite
- **Language:** TypeScript
- **Styling:** Tailwind CSS (`@tailwindcss/vite`)
- **Testing:** Vitest, jsdom, @testing-library/vue
- **Linting/formatting:** ESLint, eslint-plugin-vue, oxlint, Prettier
- **Tooling:** Husky, lint-staged, vue-tsc, vite-plugin-vue-devtools

## Getting started

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Type-Check, Compile and Minify for Production

```sh
npm run build
```

### Run unit tests

```sh
npm run test:run
```

### Lint with ESLint

```sh
npm run lint
```

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

- Chromium-based browsers (Chrome, Edge, Brave, etc.):
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Type Support for `.vue` Imports in TS

TypeScript cannot handle type information for `.vue` imports by default, so `vue-tsc` replaces the `tsc` CLI for type checking. In editors, [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) makes the TypeScript language service aware of `.vue` types.

<!-- TODO: add a screenshot once the app has visible UI beyond the default template -->

## License

No license file is present in this repository yet.
