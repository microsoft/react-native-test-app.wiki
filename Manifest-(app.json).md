**Contents**
- [Properties](#properties)
  - [components](#components)
    - [[Android] Adding Fragments](#android-adding-fragments)
    - [[iOS, macOS] Adding View Controllers](#ios-macos-adding-view-controllers)
  - [resources](#resources)
  - [android](#android)
    - [package](#android.package)
  - [ios](#ios)
    - [bundleIdentifier](#ios.bundleIdentifier)
    - [reactNativePath](#ios.reactNativePath)
  - [macos](#macos)
    - [bundleIdentifier](#macos.bundleIdentifier)
    - [reactNativePath](#macos.reactNativePath)
  - [windows](#windows)
    - [appxManifest](#windows.appxmanifest)

We use `app.json` to configure what gets bundled with the app and declare all the entry points on the home screen. The manifest must be bundled together with all your JS assets. It is usually found in `res/raw/` in the APK, and in `assets/` in the `.app` bundle.

Example `app.json` file:

```json
{
  "name": "Example",
  "displayName": "Example",
  "components": [
    {
      "appKey": "Example",
      "displayName": "App"
    }
  ],
  "resources": {
    "android": [
      "dist/res",
      "dist/main.android.jsbundle"
    ],
    "ios": [
      "dist/assets",
      "dist/main.ios.jsbundle"
    ],
    "macos": [
      "dist/assets",
      "dist/main.macos.jsbundle"
    ],
    "windows": [
      "dist/assets",
      "dist/main.windows.bundle"
    ]
  },
  "android": {
    "package": "com.react.reacttestapp"
  },
  "ios": {
    "bundleIdentifier": "com.react.ReactTestApp"
  },
  "macos": {
    "bundleIdentifier": "com.react.ReactTestApp"
  },
  "windows": {
    "appxManifest": "windows/Package.appxmanifest"
  }
}
```

## Properties

<table>
<tr>
<td valign='baseline'><a name="components" /><code>components</code></td>
<td valign='baseline'></td>
<td>

All components that should be accessible from the home screen should be declared under this property. Each component must have `appKey` set, i.e. the name that you passed to `AppRegistry.registerComponent`.

```
AppRegistry.registerComponent('Example', () => Example);
```

For each entry, you can declare additional (optional) properties:

```js
"components": [
  {
    // The app key passed to `AppRegistry.registerComponent()`
    "appKey": "Example",

    // [Optional] Name to be displayed on home screen
    "displayName": "App",

    // [Optional] Properties that should be passed to your component
    "initialProperties": {},

    // [Optional] The style in which to present your component.
    // Valid values are: "modal"
    "presentationStyle": ""
  }
]
```

#### [Android] Adding Fragments

On Android, you can add fragments to the home screen by using their fully qualified class names, e.g. `com.example.app.MyFragment`, as app key:

```js
"components": [
  {
    "appKey": "com.example.app.MyFragment",
    "displayName": "App"
  }
]
```

If you need to get the `ReactNativeHost` instance within `MyFragment`, you can request it as a service from the context:

```java
@Override
@SuppressLint("WrongConstant")
public void onAttach(@NonNull Context context) {
    super.onAttach(context);

    ReactNativeHost reactNativeHost = (ReactNativeHost)
        context.getSystemService("service:reactNativeHostService");
    ReactInstanceManager reactInstanceManager = reactNativeHost.getReactInstanceManager();
}
```

#### [iOS, macOS] Adding View Controllers

On iOS/macOS, you can have native view controllers on the home screen by using their Objective-C names as app key (Swift classes can declare Objective-C names with the [`@objc`](https://docs.swift.org/swift-book/ReferenceManual/Attributes.html#objc) attribute):

```js
"components": [
  {
    "appKey": "RTAMyViewController",
    "displayName": "App"
  }
]
```

The view controller must implement an initializer that accepts a `RCTBridge` instance:

```objc
- (nonnull instancetype)initWithBridge:(nonnull RCTBridge *)bridge;
```

</td>
</tr>

<tr>
<td valign='baseline'><a name="resources" /><code>resources</code></td>
<td valign='baseline'></td>
<td>

Here you should declare all resources that should be bundled with the app. The property can be a list of paths to resources:

```js
"resources": [
  "dist/assets",
  "dist/main.jsbundle"
]
```

Or you can declare platform specific resources using platform names as key:

```js
"resources": {
  "android": [
    "dist/res",
    "dist/main.android.jsbundle"
  ],
  "ios": [
    "dist/assets",
    "dist/main.ios.jsbundle"
  ],
  "macos": [
    "dist/assets",
    "dist/main.macos.jsbundle"
  ],
  "windows": [
    "dist/assets",
    "dist/main.windows.bundle"
  ]
}
```

A path must be relative to the path of `app.json`, and can point to both a file or a directory.

#### [iOS, macOS] Caveats

Every time you change this list, you must re-run `pod install` in order for CocoaPods to update the Xcode project.

#### [Windows] Caveats

Every time you change this list, you must re-run `yarn install-windows-test-app` in order to update the Visual Studio project.

</td>
</tr>
<!-- Android -->
<tr>
<td valign='baseline'><a name="android" /><code>android</code></td>
<td valign='baseline'></td>
<td>Android specific properties go here.</td>
</tr>
<tr>
<td valign='baseline'></td>
<td valign='baseline'><a name="android.package" /><code>package</code></td>
<td>

Use this property to set the [application ID](https://developer.android.com/studio/build/application-id) of the APK. The value is set to `applicationId` in [`build.gradle`](https://github.com/microsoft/react-native-test-app/blob/0.2.7/android/app/build.gradle#L49).

</td>
</tr>
<!-- iOS -->
<tr>
<td valign='baseline'><a name="ios" /><code>ios</code></td>
<td valign='baseline'></td>
<td>iOS specific properties go here.</td>
</tr>
<tr>
<td valign='baseline'></td>
<td valign='baseline'><a name="ios.bundleIdentifier" /><code>bundleIdentifier</code></td>
<td>

Use this property to set the [bundle identifier](https://developer.apple.com/documentation/bundleresources/information_property_list/managing_your_app_s_information_property_list) of the final app bundle. The value is set to `PRODUCT_BUNDLE_IDENTIFIER`.

</td>
</tr>
<tr>
<td valign='baseline'></td>
<td valign='baseline'><a name="ios.reactNativePath" /><code>reactNativePath</code></td>
<td>

Sets a custom path to React Native. Useful for when `require("react-native")` does not return the desired path.

</td>
</tr>
<!-- macOS -->
<tr>
<td valign='baseline'><a name="macos" /><code>macos</code></td>
<td valign='baseline'></td>
<td>macOS specific properties go here.</td>
</tr>
<tr>
<td valign='baseline'></td>
<td valign='baseline'><a name="macos.bundleIdentifier" /><code>bundleIdentifier</code></td>
<td>

Use this property to set the [bundle identifier](https://developer.apple.com/documentation/bundleresources/information_property_list/managing_your_app_s_information_property_list) of the final app bundle. The value is set to `PRODUCT_BUNDLE_IDENTIFIER`.

</td>
</tr>

<tr>
<td valign='baseline'></td>
<td valign='baseline'><a name="macos.reactNativePath" /><code>reactNativePath</code></td>
<td>

Sets a custom path to React Native for macOS. Useful for when `require("react-native-macos")` does not return the desired path.

</td>
</tr>
<!-- Windows -->
<tr>
<td valign='baseline'><a name="windows" /><code>windows</code></td>
<td valign='baseline'></td>
<td>Windows specific properties go here.</td>
</tr>
<tr>
<td valign='baseline'></td>
<td valign='baseline'><a name="windows.appxManifest" /><code>appxManifest</code></td>
<td>

Sets the path to your [app package manifest](https://docs.microsoft.com/en-us/uwp/schemas/appxpackage/appx-package-manifest). If none is set, a default manifest will be provided. Changes to this property will not be automatically be picked up; you need to re-run `yarn install-windows-test-app` to update the solution.

</td>
</tr>

<tr>
<td valign='baseline'></td>
<td valign='baseline'></td>
<td></td>
</tr>
</table>
