### Welcome to the React Native Test App wiki!

For quick start instructions, please see [Quick Start](https://github.com/microsoft/react-native-test-app#quick-start).

If you're looking to contribute directly to React Native Test App, see how to [set up the development environment here](https://github.com/microsoft/react-native-test-app#developing-react-native-test-app).

> **Contents**
> - [Supported Target Platforms](#supported-target-platforms)
> - [Dependencies](#dependencies)
>   - [Android](#android)
>   - [iOS](#ios)
> - [How the Test App Finds the JS Bundle](#how-the-test-app-finds-the-js-bundle)

## Supported Target Platforms

| Platform | Status       |
| :------- | :----------- |
| Android  | As of [v0.0.7](https://github.com/microsoft/react-native-test-app/releases/tag/0.0.7) |
| iOS      | As of [v0.0.5](https://github.com/microsoft/react-native-test-app/releases/tag/0.0.5) |
| macOS    | See [macOS v1](https://github.com/microsoft/react-native-test-app/projects/2) |
| Windows  | See [Windows v1](https://github.com/microsoft/react-native-test-app/projects/3) |
| Web      | Currently unplanned |

## Dependencies

- [Node](https://nodejs.org/) 12 LTS
- [Yarn](https://classic.yarnpkg.com/docs/install)

### Android

- [Android Studio](https://developer.android.com/studio) 3.6 or later
  - Android SDK Platform 29
  - Android SDK Build-Tools 29.0.3

To install the required SDKs, go into **Preferences** ❭ **Appearance & Behavior** ❭ **System Settings** ❭ **Android SDK**.

### iOS

- [Xcode](https://apps.apple.com/app/xcode/id497799835?mt=12) 11.3 or later
- [CocoaPods](https://cocoapods.org/)

<details>
  <summary>Development Dependencies</summary>
  <ul>
    <li><a href="https://brew.sh/">Homebrew</a></li>
  </ul>
</details>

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