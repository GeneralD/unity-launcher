# Unity Launcher

![framework](https://img.shields.io/badge/framework-Ionic-blue) ![language](https://img.shields.io/badge/language-TypeScript-blue) ![platform](https://img.shields.io/badge/platform-mobile-blue) ![status](https://img.shields.io/badge/status-archived-lightgrey)

![Unity Launcher hero banner](assets/hero.png)

> A tabbed Ionic 3 / Angular 5 launcher shell, scaffolded with Cordova and targeting the macOS desktop platform.

## Features

- Tab-based navigation shell (`Home`, `About`, `Contact`) built on `ionic-angular` 3.
- Cordova integration with native splash screen, status bar, device info, and keyboard plugins.
- Configured for the **macOS desktop** target via `cordova-osx` (in addition to the standard mobile icon/splash resource sets for iOS and Android).
- Progressive Web App scaffolding: `manifest.json` plus a `sw-toolbox` service worker.
- `@ionic/storage` and `@ionic/pro` wired in as dependencies for key-value storage and Ionic Pro tooling.

## Usage

Install dependencies, then use the Ionic app scripts:

```sh
# Install dependencies (npm or yarn — a yarn.lock is committed)
npm install

# Run a live-reload dev server in the browser
ionic serve
# or, directly via the app scripts:
npm run ionic:serve

# Produce a web build under www/
ionic build
# or:
npm run build

# Lint the TypeScript sources
npm run lint
```

To run on the configured macOS desktop target, build the Cordova platform:

```sh
cordova run osx
```

## Project layout

```text
unity-launcher/
├── config.xml              # Cordova app config (widget id, platforms, plugins, splash/icons)
├── ionic.config.json       # Ionic project config (ionic-angular + cordova integration)
├── package.json            # Dependencies and ionic-app-scripts run scripts
├── tsconfig.json           # TypeScript compiler config
├── tslint.json             # TSLint rules
├── .editorconfig
├── resources/              # App icon / splash source art (android, ios)
└── src/
    ├── index.html          # App host page
    ├── manifest.json       # PWA manifest
    ├── service-worker.js    # sw-toolbox service worker
    ├── app/
    │   ├── app.component.ts # Root component; boots into TabsPage
    │   ├── app.module.ts    # Root NgModule (declares pages + native providers)
    │   ├── app.html
    │   ├── app.scss
    │   └── main.ts          # Bootstrap entry
    ├── pages/
    │   ├── tabs/            # Tab container (Home / About / Contact)
    │   ├── home/            # Home tab
    │   ├── about/           # About tab
    │   └── contact/         # Contact tab
    ├── assets/
    │   └── imgs/logo.png
    └── theme/
        └── variables.scss  # Ionic Sass theme variables

# Generated / build artifacts (not part of the source):
#   node_modules/  www/  platforms/  plugins/
```

## Tech stack

- **Framework:** Ionic 3 (`ionic-angular` 3.9.2) on Angular 5.0.1
- **Language:** TypeScript 2.4.2
- **Native bridge:** Cordova (platform: `osx` via `cordova-osx`) with `@ionic-native` wrappers
- **Build:** `@ionic/app-scripts` 3.1.2
- **Plugins:** splash screen, status bar, device, keyboard, whitelist, ionic-webview
- **Extras:** `@ionic/storage`, `@ionic/pro`, `sw-toolbox` service worker, `ionicons` 3
- **Reactive:** RxJS 5.5.2, zone.js

<sub>Migrated from a self-hosted Ionic Git server. Commit history preserved as-is.</sub>
