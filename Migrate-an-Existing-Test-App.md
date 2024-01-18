**Contents**
1. [Before We Start](#before-we-start)
3. [Initialize a New Test App](#initialize-a-new-test-app)
3. [Copy Files from Existing Test App](#copy-files-from-existing-test-app)
4. [Configure the Test App](#configure-the-test-app)
5. [Building the Test App](#building-the-test-app)
6. [Further Reading](#further-reading)
7. [Known Issues](#known-issues)

## Before We Start

This easiest way to migrate an existing test app is to generate a new one with `react-native-test-app`, and move your code over one file at a time. To make this a little easier to follow, we'll be using [`react-native-webview`](https://github.com/react-native-webview/react-native-webview) as an example.

If you prefer to skip right to the end, you can find the full PR here: [react-native-webview/react-native-webview#2148](https://github.com/react-native-webview/react-native-webview/pull/2148).

## Initialize a New Test App

Starting with a fresh clone of `react-native-webview`:

1. First, we need to move the current example app out of the way
   ```sh
   mv example example-prev
   ```
2. Add `react-native-test-app` as a dev dependency
   ```sh
   yarn add react-native-test-app --dev
   # OR: npm add react-native-test-app --save-dev
   ```
3. Initialize a new test app
   ```sh
   yarn init-test-app 
   # OR: npx init-test-app
   
   # ✔ What is the name of your test app? … WebviewExample
   # ✔ Which platforms do you need test apps for? › Android, iOS, macOS, Windows
   # ✔ Where should we create the new project? … example
   ```
   Here you should pick the platforms that you do support. You can always add more platform later using `configure-test-app`.

   Keep in mind that, during this generation, the script will go look for pre-existing references of the React Native version used in your repository (ex. in your lock file) and use that as the version of React Native to use for RNTA. You can easily change it afterwards if you'd rather have your example app on a different version, or latest.

## Copy Files from Existing Test App

This is going to vary from project to project. For `react-native-webview`, we needed the following files:

```sh
rm App.js
cp -R ../example-prev/App.tsx .
cp -R ../example-prev/assets .
cp -R ../example-prev/examples .
```

## Configure the Test App

First, make sure that your component is added to `package.json`. The easiest way to do that is to add a file reference. If you're using workspaces, you can use [workspace ranges](https://yarnpkg.com/features/workspaces#workspace-ranges-workspace) instead.

```diff
     "react": "16.11.0",
     "react-native": "0.62.3",
     "react-native-macos": "^0.62.0",
+    "react-native-webview": "../",
     "react-native-windows": "^0.62.0"
   },
   "devDependencies": {
```

If you are using the relative path as shown in the code snippet above, you will very likely also need to change your `metro.config.js` to add this to the config:

```diff
+ const path = require('path');
const { makeMetroConfig } = require('@rnx-kit/metro-config');

module.exports = makeMetroConfig({
  transformer: {
    getTransformOptions: async () => ({
      transform: {
        experimentalImportSupport: false,
        inlineRequires: false,
      },
    }),
  },
+  watchFolders: [path.join(__dirname, 'node_modules', 'react-native-webview')],
});
```

Next, we need to open `app.json` and make sure that the `WebviewExample` component object is present:

```diff
   "name": "WebviewExample",
   "displayName": "WebviewExample",
   "components": [
    {
      "appKey": "WebviewExample",       // THIS PART HERE
      "displayName": "WebviewExample"   // THIS PART HERE
    }
   ],
   "resources": {
     "android": [
```

`appKey` is the first argument you pass to `AppRegistry.registerComponent("WebviewExample", ...)`. Adding an entry for every `AppRegistry.registerComponent()` call you have is a good start - if you have more than one. You can also add the same app key, but with different initial properties. You can read more about that and other things you can configure in [Manifest (app.json)](https://github.com/microsoft/react-native-test-app/wiki/Manifest-(app.json)).

On top of this, remember to add any other native-side build configuration settings that were present in the `example-prev`, such as extra references in the `android/build.gradle`, as we had to do when migrating `@react-native-community/blur` [in this PR](https://github.com/Kureev/react-native-blur/pull/484/files) (we needed to add `maven { url 'https://www.jitpack.io/' }` to ingest one non-standard dependency).

## Building the Test App

Now we should be good to go:

1. Install npm dependencies
   ```sh
   yarn
   # OR: npm i
   ```
2. Build and run the test app
   ```sh
   pod install --project-directory=ios
   yarn ios
   # OR: npm run ios
   yarn android
   # OR: npm run android
   ```
3. While the app is building, you should start the dev server in a new terminal
   ```sh
   yarn start
   # OR: npm run start
   ```

If you want to start the test app for other platforms, have a look at [Quick Start](https://github.com/microsoft/react-native-test-app#quick-start).

## Further Reading

All configuration of the test app is done via `app.json` (otherwise known as the manifest). You can learn more about that in [Manifest (app.json)](https://github.com/microsoft/react-native-test-app/wiki/Manifest-%28app.json%29).

Additionally, you can find platform specific documentation below:

- [Android](https://github.com/microsoft/react-native-test-app/wiki/Android-Specifics)
- [iOS/macOS](https://github.com/microsoft/react-native-test-app/wiki/iOS-and-macOS-Specifics)
- [Windows](https://github.com/microsoft/react-native-test-app/wiki/Windows-Specifics)

## Known Issues

For a list of known issues and workarounds, please see [Troubleshooting](https://github.com/microsoft/react-native-test-app/wiki/Troubleshooting).