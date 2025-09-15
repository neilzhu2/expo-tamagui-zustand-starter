# Expo + Tamagui + Zustand Starter

A minimal Expo Router app wired with **Tamagui** (UI + theming) and **Zustand** (state).
Works out of the box with **Expo Go** on iOS/Web.

## What’s included

- Expo SDK 53, Expo Router 5
- Tamagui 1.132.24 with `@tamagui/babel-plugin` configured
- Zustand store at `stores/useSettings.ts`
- Basic theming via `tamagui.config.ts`
- React Native Reanimated already added in Babel
- iOS/Web scripts

## Quick start (existing clone)

```bash
npm ci
npx expo start --localhost -i

Press i to open iOS simulator

Press w for web

If you change Babel/Tamagui config, restart with cache clear:
npx expo start -c --localhost -i

-----------------
Create a new project from this template
Option A (recommended): Use on GitHub

Click Use this template on GitHub and create a new repo.

Clone your new repo locally.

Rename the folder to your project name.

Update app.json:

"name": human-friendly name

"slug": URL-safe name (used by Expo)

Install & run:

npm ci
npx expo start --localhost -i

Option B: Local copy

Duplicate this folder and rename it to your project name.

Re-initialize Git and connect to your new repo:

rm -rf .git
git init
git add -A
git commit -m "init <your-project> from template"
git branch -M main
git remote add origin <NEW_REPO_HTTPS_URL>
git push -u origin main


Update app.json "name" and "slug".

Tip: later, when you eject or build dev clients, you’ll set bundle identifiers (iOS) / applicationId (Android). Not needed for Expo Go.

New machine setup

Node LTS (18+; 20 recommended)

Xcode (for iOS Simulator)

Optional (only if you run expo prebuild or dev clients):

sudo gem install cocoapods


Then:

npm ci
npx expo start --localhost -i

Tamagui tips

Keep tamagui and all @tamagui/* packages on the same version.

If you ever see “Can’t find Tamagui configuration”, verify:

npx @tamagui/cli check


Edit tokens/themes in tamagui.config.ts.

Troubleshooting

Black screen in simulator (stale Expo Go):

xcrun simctl uninstall booted host.exp.Exponent || true
npx expo start --localhost -c


Weird plugin/babel errors after edits:

npx expo start -c


Metro can’t find modules: ensure you’re in the project folder and you ran npm ci.

Folder notes

This template tracks only source code. Generated outputs (like node_modules, web-build, ios, android, etc.) are intentionally git-ignored.

Update .gitignore if your workflow needs different behavior.

Enjoy building! 🚀


If you want, I can also add a tiny Node script later that auto-updates `app.json` (`name`/`slug`) from a single command to speed up renaming.
