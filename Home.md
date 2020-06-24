### Welcome to the React Native Test App wiki!

For quick start instructions, please see [Quick Start](https://github.com/microsoft/react-native-test-app#quick-start).

If you're looking to contribute directly to React Native Test App, see how to [set up the development environment here](https://github.com/microsoft/react-native-test-app#developing-react-native-test-app).

> **Contents**
> - [React Native Versions](#react-native-versions)
> - [Supported Target Platforms](#supported-target-platforms)
> - [Dependencies](#dependencies)
> - [Flipper](#flipper)
> - [Folder Structures](#folder-structures)
> - [How the Test App Finds the JS Bundle](#how-the-test-app-finds-the-js-bundle)

## React Native Versions

Unless specified otherwise, `react-native-test-app` supports the following versions:

| Version | Support |
| :------ | :------ |
| master  | Since [0.1.15](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.15) |
| 0.63    | Since [0.1.15](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.15) |
| 0.62    | Since [0.1.11](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.11) |
| 0.61    | Since [0.1.x](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.0) |
| 0.60    | Since [0.0.x](https://github.com/microsoft/react-native-test-app/releases/tag/0.0.2) |

## Supported Target Platforms

| Platform | Status       |
| :------- | :----------- |
| Android  | Since [v0.0.7](https://github.com/microsoft/react-native-test-app/releases/tag/0.0.7) |
| iOS      | Since [v0.0.5](https://github.com/microsoft/react-native-test-app/releases/tag/0.0.5) |
| macOS    | Since [v0.0.16](https://github.com/microsoft/react-native-test-app/releases/tag/0.0.16) |
| Windows  | See [Windows v1](https://github.com/microsoft/react-native-test-app/projects/3) |
| Web      | Currently unplanned |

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
- **[dev]** [Node](https://nodejs.org/) 12 LTS
- **[dev]** [Yarn](https://classic.yarnpkg.com/docs/install)

## Flipper

As of [0.1.13](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.13), [Flipper](https://fbflipper.com/) is enabled by default if you're on React Native 0.62 or greater. You don't have to make any changes locally. If you need to use a specific version or want to disable it, follow the instructions below.

### Android

You can explicitly set a version or disable Flipper entirely by defining `FLIPPER_VERSION` in your `gradle.properties`:

```ini
# These properties are required to enable AndroidX for the test app.
android.useAndroidX=true
android.enableJetifier=true

# To use Flipper 0.33.1:
FLIPPER_VERSION=0.33.1

# To disable Flipper, set it to `false` instead:
#FLIPPER_VERSION=false
```

### iOS

You can explicitly set a version or disable Flipper entirely by adding `use_flipper!` to your `Podfile` just above `use_test_app!`.

```ruby
require_relative '../node_modules/react-native-test-app/test_app.rb'

workspace 'Example.xcworkspace'

# To use Flipper 0.33.1:
use_flipper!({ 'Flipper' => '~> 0.33.1' })

# To disable Flipper, just pass `false` instead:
#use_flipper!(false)

use_test_app!
```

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