Install `react-native-test-app` as a dev dependency. We will use the wizard to
generate your test app:

**Yarn:**

```sh
yarn add react-native-test-app --dev
yarn init-test-app
```

**npm:**

```sh
npm install react-native-test-app --save-dev
npx init-test-app
```

In this example, we will create a project named "sample" in `sample` folder with
test apps for all platforms:

```sh
✔ What is the name of your test app? … sample
? Which platforms do you need test apps for? ›
Instructions:
    ↑/↓: Highlight option
    ←/→/[space]: Toggle selection
    a: Toggle all
    enter/return: Complete answer
◉   Android
◉   iOS
◉   macOS
◉   Windows
✔ Where should we create the new project?? … sample
```

Install npm dependencies inside the new project folder:

**Yarn:**

```sh
cd sample
yarn
```

**npm:**

```sh
cd sample
npm install
```

Once the dependencies are installed, follow the platform specific instructions
below.

## Platform specific instructions

### Android

Bundle the JS code and assets by running:

**Yarn:**

```sh
yarn build:android
```

**npm:**

```sh
npm run build:android
```

If you're going to use the development server, you can skip this step.

To start the Android app, run:

**Yarn:**

```sh
yarn android
```

**npm:**

```sh
npm run android
```

Alternatively, you can also run the app within Android Studio by pointing it to
the `android` folder.

### iOS

Bundle the JS code and assets by running:

**Yarn:**

```sh
yarn build:ios
```

**npm:**

```sh
npm run build:ios
```

If you're going to use the development server, you can skip this step.

Before you can run the iOS app, you must first install its native dependencies:

```sh
pod install --project-directory=ios
```

This command is also responsible for generating the Xcode project. To start the
iOS app, run:

**Yarn:**

```sh
yarn ios
```

**npm:**

```sh
npm run ios
```

Alternatively, you can also run the app within Xcode by opening the Xcode
workspace:

```sh
open ios/Sample.xcworkspace
```

> [!NOTE]
>
> If you made changes to `app.json` or any other assets, you should re-run
> `pod install` to make sure that the changes are included in the Xcode project.

### macOS

Bundle the JS code and assets by running:

**Yarn:**

```sh
yarn build:macos
```

**npm:**

```sh
npm run build:macos
```

If you're going to use the development server, you can skip this step.

Before you can run the macOS app, you must first install its native dependencies:

```sh
pod install --project-directory=macos
```

This command is also responsible for generating the Xcode project. To start the
macOS app, run:

**Yarn:**

```sh
yarn macos
```

**npm:**

```sh
npm run macos
```

Alternatively, you can also run the app within Xcode by opening the Xcode
workspace:

```sh
open macos/Sample.xcworkspace
```

> [!NOTE]
>
> If you made changes to `app.json` or any other assets, you should re-run
> `pod install` to make sure that the changes are included in the Xcode project.

### Windows

Bundle the JS code and assets by running:

**Yarn:**

```sh
yarn build:windows
```

**npm:**

```sh
npm run build:windows
```

Before you can run the Windows app, you must first generate the project:

```sh
npx install-windows-test-app --use-nuget
```

To start the Windows app, run:

**Yarn:**

```sh
yarn windows
```

**npm:**

```sh
npm run windows
```

Alternatively, you can also run the app within Visual Studio by opening the
solution file:

```
start windows/Sample.sln
```

If you choose to use Visual Studio, make sure the target platform is set to
`x64`. It is usually set to `ARM` by default.

> [!NOTE]
>
> If you made changes to `app.json` or any other assets, you should re-run
> `install-windows-test-app` to make sure that the changes are included in the
> Visual Studio project.
