Viewfinder is an experimental, special mode of the example app modified to become a standalone app that can be used in arbitrary React Native projects.

## Build

Run the prepare script:

```sh
node scripts/prepare-viewfinder.mjs
```

This will modify `package.json` and `app.json`, and install dependencies. The script uses [`@rnx-kit/align-deps`](https://microsoft.github.io/rnx-kit/docs/dependencies) to ensure all the dependencies are up-to-date.

Next, build for the desired platform:

```sh
cd example

# Android
yarn build:android
yarn android

# iOS
yarn build:ios
yarn ios
```

## Usage

Once the app is installed, you can start up Metro dev server and the app should automatically connect to it. If you're using [`@rnx-kit/cli`](https://microsoft.github.io/rnx-kit/docs/guides/bundling), you can also scan the QR code to connect to the server:

| Android | iOS |
| :-----: | :-: |
| ![device-2022-09-21-165034](https://user-images.githubusercontent.com/4123478/191537395-b3beb6ca-499d-412c-ba7d-86220ffdb593.gif) | ![RPReplay_Final1663675736](https://user-images.githubusercontent.com/4123478/191255084-53bdbee8-7eb4-44a7-9f62-4990e9f6364e.gif) |