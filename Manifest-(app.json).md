> **Contents**
> - [Properties](#properties)
>   - [components](#components)
>     - [[Android] Adding Fragments](#android-adding-fragments)
>     - [[iOS, macOS] Adding View Controllers](#ios-macos-adding-view-controllers)
>   - [resources](#resources)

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
    "ios": [
      "dist/assets",
      "dist/main.jsbundle"
    ],
    "android": [
      "dist/res",
      "dist/main.jsbundle"
    ]
  }
}
```

## Properties

#### `components`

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

    // Name to be displayed on home screen
    "displayName": "App",

    // Properties that should be passed to your component
    "initialProperties": {}
  }
]
```

##### [Android] Adding Fragments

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

##### [iOS, macOS] Adding View Controllers

On iOS/macOS, you can have native view controllers on the home screen by using their Objective-C names as app key (Swift classes can declare Objective-C names with the [`@objc`](https://docs.swift.org/swift-book/ReferenceManual/Attributes.html#objc) attribute):

```js
"components": [
  {
    "appKey": "RTAMyViewController",
    "displayName": "App"
  }
]
```

#### `resources`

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
  "ios": [
    "dist/assets",
    "dist/main.jsbundle"
  ],
  "android": [
    "dist/res",
    "dist/main.jsbundle"
  ]
}
```

A path must be relative to the path of `app.json`, and can point to both a file or a directory.

##### [iOS, macOS] Caveats

Every time you change this list, you must re-run `pod install` in order for CocoaPods to update the Xcode project.
