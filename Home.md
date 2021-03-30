### Welcome to the React Native Test App wiki!

For quick start instructions, please see [Quick Start](https://github.com/microsoft/react-native-test-app#quick-start).

If you're looking to contribute directly to React Native Test App, see how to [set up the development environment here](https://github.com/microsoft/react-native-test-app#developing-react-native-test-app).

> **Contents**
> - [React Native Versions](#react-native-versions)
> - [Supported Target Platforms](#supported-target-platforms)
> - [Dependencies](#dependencies)
> - [Folder Structures](#folder-structures)
> - [How the Test App Finds the JS Bundle](#how-the-test-app-finds-the-js-bundle)

## React Native Versions

Unless specified otherwise, `react-native-test-app` supports the following targets and versions:

| Version | Android | iOS     | macOS   | Windows | Web     |
| :------ | :------ | :------ | :------ | :------ | :------ |
| master (see [instructions](Building-React-Native-From-Source)) | [0.1.15](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.15)+ | [0.1.15](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.15)+ | [0.1.15](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.15)+ | | |
| 0.64    | [0.4.4](https://github.com/microsoft/react-native-test-app/releases/tag/0.4.4)+ | [0.4.4](https://github.com/microsoft/react-native-test-app/releases/tag/0.4.4)+ | | [0.5.2](https://github.com/microsoft/react-native-test-app/releases/tag/0.5.2)+ | |
| 0.63    | [0.1.15](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.15)+ | [0.1.15](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.15)+ | [0.3.0](https://github.com/microsoft/react-native-test-app/releases/tag/0.3.0)+ | [0.2.2](https://github.com/microsoft/react-native-test-app/releases/tag/0.2.2)+ | |
| 0.62    | [0.1.11](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.11)+ | [0.1.11](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.11)+ | [0.1.37](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.37)+ | [0.2.0](https://github.com/microsoft/react-native-test-app/releases/tag/0.2.0)+ | |
| 0.61    | [0.1.0](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.0)+ | [0.1.0](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.0)+ | [0.1.0](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.0)+ | -- | |
| 0.60    | [0.0.7](https://github.com/microsoft/react-native-test-app/releases/tag/0.0.7)+ | [0.0.5](https://github.com/microsoft/react-native-test-app/releases/tag/0.0.5)+ | [0.0.16](https://github.com/microsoft/react-native-test-app/releases/tag/0.0.16)+ | -- | |

Support for web is currently unplanned.

## Dependencies

- **Android**:
  - [Android Studio](https://developer.android.com/studio) 3.6 or later
    - Android SDK Platform 29
    - Android SDK Build-Tools 29.0.3
    - To install the required SDKs, go into **Preferences** ❭ **Appearance &
      Behavior** ❭ **System Settings** ❭ **Android SDK**.
- **iOS/macOS**:
  - [Xcode](https://apps.apple.com/app/xcode/id497799835?mt=12) 11.3 or later
  - [CocoaPods](https://cocoapods.org/)
  - **[dev]** [Homebrew](https://brew.sh/)
- **Windows**:
  - Ensure that
    [Developer Mode](https://docs.microsoft.com/en-us/windows/uwp/get-started/enable-your-device-for-development)
    is turned on in Windows Settings app
  - Install development dependencies as described in the
    [React Native for Windows documentation](https://microsoft.github.io/react-native-windows/docs/rnw-dependencies)
- **[dev]** [Node](https://nodejs.org/) 12 LTS
- **[dev]** [Yarn](https://classic.yarnpkg.com/docs/install)

## Folder Structures

While we try not to hard code any assumptions, we've only tested `react-native-test-app` with the following project folder structures:

1. "Common" package folder structure where each platform has its own folder:

    ```
    my-awesome-component
    ├── android
    │   └── settings.gradle
    ├── example
    │   ├── App.js
    │   └── package.json
    ├── ios
    │   └── Podfile
    ├── macos
    │   └── Podfile
    ├── package.json
    └── src
    ```

2. Monorepos where each platform is its own package:

    ```
    my-awesome-component
    ├── package.json
    └── packages
        ├── my-awesome-component-android
        │   ├── build.gradle
        │   ├── package.json
        │   ├── settings.gradle
        │   └── src
        ├── my-awesome-component-core
        │   ├── package.json
        │   └── src
        ├── my-awesome-component-ios
        │   ├── Podfile
        │   ├── package.json
        │   └── src
        └── my-awesome-component-macos
            ├── Podfile
            ├── package.json
            └── src
    ```

## How the Test App Finds the JS Bundle

When the test app is instructed to load the embedded JS bundle, it will look for and load the first file it finds from the list, starting from the top:

1. `index.[platform].jsbundle`
2. `main.[platform].jsbundle`
3. `index.mobile.jsbundle`
4. `main.mobile.jsbundle`
5. `index.native.jsbundle`
6. `main.native.jsbundle`
7. `index.jsbundle`
8. `main.jsbundle`

When loading from the dev server, the test app will attempt to load `http://localhost:8081/index.bundle` by default.