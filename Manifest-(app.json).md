**Contents**
- [Properties](#properties)
  - [version](#version)
  - [bundleRoot](#bundleRoot)
  - [singleApp](#singleApp)
  - [components](#components)
    - [[Android] Adding Fragments](#android-adding-fragments)
    - [[iOS, macOS] Adding View Controllers](#ios-macos-adding-view-controllers)
  - [resources](#resources)
  - [android](#android)
    - [package](#android.package)
    - [versionCode](#android.versionCode)
    - [signingConfigs](#android.signingConfigs)
  - [ios](#ios)
    - [bundleIdentifier](#ios.bundleIdentifier)
    - [buildNumber](#ios.buildNumber)
    - [codeSignEntitlements](#ios.codeSignEntitlements)
    - [codeSignIdentity](#ios.codeSignIdentity)
    - [developmentTeam](#ios.developmentTeam)
    - [reactNativePath](#ios.reactNativePath)
  - [macos](#macos)
    - [bundleIdentifier](#macos.bundleIdentifier)
    - [buildNumber](#macos.buildNumber)
    - [codeSignEntitlements](#macos.codeSignEntitlements)
    - [codeSignIdentity](#macos.codeSignIdentity)
    - [developmentTeam](#macos.developmentTeam)
    - [reactNativePath](#macos.reactNativePath)
  - [windows](#windows)
    - [appxManifest](#windows.appxmanifest)
    - [certificateKeyFile](#windows.certificateKeyFile)
    - [certificatePassword](#windows.certificatePassword)
    - [certificateThumbprint](#windows.certificateThumbprint)

We use `app.json` to configure what gets bundled with the app and declare all the entry points on the home screen. The manifest must be bundled together with all your JS assets. It is usually found in `res/raw/` in the APK, and in `assets/` in the `.app` bundle.

Example `app.json` file:

```json
{
  "name": "Example",
  "displayName": "Example",
  "bundleRoot": "main",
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
<td valign='baseline'><a name="version" />version</td>
<td>

The app version shown to users. The required format is three period-separated
integers, such as 1.3.11.

- **Android**: Equivalent to setting
  [`versionName`](https://developer.android.com/studio/publish/versioning#appversioning).
- **iOS**: This is the same as setting
  [`CFBundleShortVersionString`](https://developer.apple.com/documentation/bundleresources/information_property_list/cfbundleshortversionstring)
  in `Info.plist`.
- **macOS**: This is the same as setting
  [`CFBundleShortVersionString`](https://developer.apple.com/documentation/bundleresources/information_property_list/cfbundleshortversionstring)
  in `Info.plist`.
- **Windows**: Please see [`windows.appxmanifest`](#windows.appxmanifest) for
  how to use a custom
  [app package manifest](https://docs.microsoft.com/en-us/uwp/schemas/appxpackage/appx-package-manifest)
  instead.

</td>
</tr>
<tr>
<td valign='baseline'><a name="bundleRoot" />bundleRoot</td>
<td>

Specifies the root of the bundle file name. E.g., if the bundle file is
`index.[platform].bundle`, `index` is the bundle root.

Defaults to `index` and `main`.

When set, the test app will look for the following files on startup:

- `myRoot.[platform].jsbundle`
- `myRoot.[platform].bundle`
- `myRoot.native.jsbundle`
- `myRoot.native.bundle`
- `myRoot.jsbundle`
- `myRoot.bundle`

Introduced in
<a href='//github.com/microsoft/react-native-test-app/releases/tag/0.9.0'>0.9.0</a>.

</td>
</tr>
<tr>
<td valign='baseline'><a name="singleApp" />singleApp</td>
<td>

In single-app mode, the component with the specified slug gets launched
automatically, essentially behaving as a normal app.

Defaults to multi-app mode.

For more details, see [its dedicated page](Single-app-Mode).

Introduced in
<a href='//github.com/microsoft/react-native-test-app/releases/tag/1.3.0'>1.3.0</a>.

</td>
</tr>
<tr>
<td valign='baseline'><a name="components" />components</td>
<td>

All components that should be accessible from the home screen should be declared
under this property. Each component must have `appKey` set, i.e. the name that
you passed to `AppRegistry.registerComponent`.

```javascript
AppRegistry.registerComponent("Example", () => Example);
```

For each entry, you can declare additional (optional) properties:

```javascript
{
  "components": [
    {
      // The app key passed to `AppRegistry.registerComponent()`
      "appKey": "Example",

      // [Optional] Name to be displayed on home screen
      "displayName": "App",

      // [Optional] Properties that should be passed to your component
      "initialProperties": {
        "concurrentRoot": false
      },

      // [Optional] The style in which to present your component.
      // Valid values are: "modal"
      "presentationStyle": "",

      // [Optional] URL slug that uniquely identifies this component.
      // Used for deep linking.
      "slug": ""
    }
  ]
}
```

If you're on React Native 0.69 and want to enable
[Concurrent React](https://reactjs.org/blog/2022/03/29/react-v18.html#what-is-concurrent-react),
set `"concurrentRoot": true` in `initialProperties`.

<a name='android-adding-fragments' />

#### [Android] Adding Fragments

On Android, you can add fragments to the home screen by using their fully
qualified class names, e.g. `com.example.app.MyFragment`, as app key:

```javascript
"components": [
  {
    "appKey": "com.example.app.MyFragment",
    "displayName": "App"
  }
]
```

If you need to get the `ReactNativeHost` instance within `MyFragment`, you can
request it as a service from the context:

```java
@Override
@SuppressLint("WrongConstant")
public void onAttach(@NonNull Context context) {
    super.onAttach(context);

    ReactNativeHost reactNativeHost = (ReactNativeHost)
        context.getSystemService("service:reactNativeHostService");
    ReactInstanceManager reactInstanceManager =
        reactNativeHost.getReactInstanceManager();
}
```

<a name='ios-macos-adding-view-controllers' />

#### [iOS, macOS] Adding View Controllers

On iOS/macOS, you can have native view controllers on the home screen by using
their Objective-C names as app key (Swift classes can declare Objective-C names
with the
<a href='https://docs.swift.org/swift-book/ReferenceManual/Attributes.html#objc'>`@objc`</a>
attribute):

```javascript
"components": [
  {
    "appKey": "RTAMyViewController",
    "displayName": "App"
  }
]
```

The view controller must implement an initializer that accepts a `RCTBridge`
instance:

```objc
- (nonnull instancetype)initWithBridge:(nonnull RCTBridge *)bridge;
```

</td>
</tr>
<tr>
<td valign='baseline'><a name="resources" />resources</td>
<td>

Here you should declare all resources that should be bundled with the app. The
property can be a list of paths to resources:

```javascript
"resources": [
  "dist/assets",
  "dist/main.jsbundle"
]
```

Or you can declare platform specific resources using platform names as key:

```javascript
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

A path must be relative to the path of `app.json`, and can point to both a file
or a directory.

</td>
</tr>
<tr>
<td valign='baseline'><a name="android" />android</td>
<td>

Android specific properties go here.

</td>
</tr>
<tr>
<td valign='baseline'><a name="android.package" />.package</td>
<td>

Use this property to set the <a href='https://developer.android.com/studio/build/application-id'>application ID</a> of the APK. The value is set to `applicationId` in `build.gradle`.

</td>
</tr>
<tr>
<td valign='baseline'><a name="android.versionCode" />.versionCode</td>
<td>

A positive integer used as an internal version number. Google uses this number
to determine whether one version is more recent than another. See
[Version your app](https://developer.android.com/studio/publish/versioning#appversioning)
for more on how it is used and how it differs from [`version`](#version).

</td>
</tr>
<tr>
<td valign='baseline'><a name="android.signingConfigs" />.signingConfigs</td>
<td>

Use this to set the
<a href='https://developer.android.com/studio/publish/app-signing'>signing
configurations</a> for the app.

The JSON schema follows the Gradle DSL very closely. Below is what one would add
for the debug and release flavors:

```javascript
{
  "android": {
    "signingConfigs": {
      "debug": {                          // optional
        "keyAlias": "androiddebugkey",    // defaults to "androiddebugkey"
        "keyPassword": "android",         // defaults to "android
        "storeFile": "debug.keystore",    // required
        "storePassword": "android"        // defaults to "android
      },
      "release": {                        // optional
        "keyAlias": "androiddebugkey",    // defaults to "androiddebugkey"
        "keyPassword": "android",         // defaults to "android
        "storeFile": "release.keystore",  // required
        "storePassword": "android"        // defaults to "android
      }
    }
  }
}
```

Introduced in
<a href='//github.com/microsoft/react-native-test-app/releases/tag/0.11.0'>0.11.0</a>.

</td>
</tr>
<tr>
<td valign='baseline'>..debug</td>
<td>

Use this property for the debug signing config for the app. The value `storeFile` is required. Android defaults will be provided for other properties.

</td>
</tr>
<tr>
<td valign='baseline'>...keyAlias</td>
<td>

Use this property to specify the alias of key to use in the store

</td>
</tr>
<tr>
<td valign='baseline'>...keyPassword</td>
<td>

Use this property to specify the password of key in the store

</td>
</tr>
<tr>
<td valign='baseline'>...storeFile</td>
<td>

Use this property to specify the relative file path to the key store file

</td>
</tr>
<tr>
<td valign='baseline'>...storePassword</td>
<td>

Use this property to specify the password of the key store

</td>
</tr>
<tr>
<td valign='baseline'>..release</td>
<td>

Use this property for the release signing config for the app. The value `storeFile` is required. Android defaults will be provided for other properties.

</td>
</tr>
<tr>
<td valign='baseline'>...keyAlias</td>
<td>

Use this property to specify the alias of key to use in the store

</td>
</tr>
<tr>
<td valign='baseline'>...keyPassword</td>
<td>

Use this property to specify the password of key in the store

</td>
</tr>
<tr>
<td valign='baseline'>...storeFile</td>
<td>

Use this property to specify the relative file path to the key store file

</td>
</tr>
<tr>
<td valign='baseline'>...storePassword</td>
<td>

Use this property to specify the password of the key store

</td>
</tr>
<tr>
<td valign='baseline'><a name="ios" />ios</td>
<td>

iOS specific properties go here.

</td>
</tr>
<tr>
<td valign='baseline'><a name="ios.bundleIdentifier" />.bundleIdentifier</td>
<td>

Use this property to set the bundle identifier of the final app bundle. This is the same as setting `PRODUCT_BUNDLE_IDENTIFIER` in Xcode.

</td>
</tr>
<tr>
<td valign='baseline'><a name="ios.buildNumber" />.buildNumber</td>
<td>

Similar to [`version`](#version), but is not shown to users. This is a required
key for App Store. The equivalent key in `Info.plist` is
[`CFBundleVersion`](https://developer.apple.com/documentation/bundleresources/information_property_list/cfbundleversion).

</td>
</tr>
<tr>
<td valign='baseline'><a name="ios.codeSignEntitlements" />.codeSignEntitlements</td>
<td>

Specifies the path to a custom
<a href='https://developer.apple.com/documentation/bundleresources/entitlements'>Entitlements</a>
file. The path should be relative to `app.json`. This is the same as setting
`CODE_SIGN_ENTITLEMENTS` in Xcode.

Introduced in
<a href='//github.com/microsoft/react-native-test-app/releases/tag/0.9.7'>0.9.7</a>.

</td>
</tr>
<tr>
<td valign='baseline'><a name="ios.codeSignIdentity" />.codeSignIdentity</td>
<td>

Sets the
<a href='https://developer.apple.com/library/archive/documentation/Security/Conceptual/CodeSigningGuide/Procedures/Procedures.html#//apple_ref/doc/uid/TP40005929-CH4-SW1'>code
signing identity</a> to use when signing code. This is the same as setting
`CODE_SIGN_IDENTITY` in Xcode.

Introduced in
<a href='//github.com/microsoft/react-native-test-app/releases/tag/0.9.7'>0.9.7</a>.

</td>
</tr>
<tr>
<td valign='baseline'><a name="ios.developmentTeam" />.developmentTeam</td>
<td>

Sets the
<a href='https://help.apple.com/xcode/mac/current/#/dev23aab79b4'>development
team</a> that the app should be assigned to. This is the same as setting
`DEVELOPMENT_TEAM` in Xcode.

Introduced in
<a href='//github.com/microsoft/react-native-test-app/releases/tag/0.9.7'>0.9.7</a>.

</td>
</tr>
<tr>
<td valign='baseline'><a name="ios.reactNativePath" />.reactNativePath</td>
<td>

Sets a custom path to React Native. Useful for when `require("react-native")` does not return the desired path.

</td>
</tr>
<tr>
<td valign='baseline'><a name="macos" />macos</td>
<td>

macOS specific properties go here.

</td>
</tr>
<tr>
<td valign='baseline'><a name="macos.bundleIdentifier" />.bundleIdentifier</td>
<td>

Use this property to set the bundle identifier of the final app bundle. This is the same as setting `PRODUCT_BUNDLE_IDENTIFIER` in Xcode.

</td>
</tr>
<tr>
<td valign='baseline'><a name="macos.buildNumber" />.buildNumber</td>
<td>

Similar to [`version`](#version), but is not shown to users. This is a required
key for App Store. The equivalent key in `Info.plist` is
[`CFBundleVersion`](https://developer.apple.com/documentation/bundleresources/information_property_list/cfbundleversion).

</td>
</tr>
<tr>
<td valign='baseline'><a name="macos.codeSignEntitlements" />.codeSignEntitlements</td>
<td>

Specifies the path to a custom
<a href='https://developer.apple.com/documentation/bundleresources/entitlements'>Entitlements</a>
file. The path should be relative to `app.json`. This is the same as setting
`CODE_SIGN_ENTITLEMENTS` in Xcode.

Introduced in
<a href='//github.com/microsoft/react-native-test-app/releases/tag/0.9.7'>0.9.7</a>.

</td>
</tr>
<tr>
<td valign='baseline'><a name="macos.codeSignIdentity" />.codeSignIdentity</td>
<td>

Sets the
<a href='https://developer.apple.com/library/archive/documentation/Security/Conceptual/CodeSigningGuide/Procedures/Procedures.html#//apple_ref/doc/uid/TP40005929-CH4-SW1'>code
signing identity</a> to use when signing code. This is the same as setting
`CODE_SIGN_IDENTITY` in Xcode.

Introduced in
<a href='//github.com/microsoft/react-native-test-app/releases/tag/0.9.7'>0.9.7</a>.

</td>
</tr>
<tr>
<td valign='baseline'><a name="macos.developmentTeam" />.developmentTeam</td>
<td>

Sets the
<a href='https://help.apple.com/xcode/mac/current/#/dev23aab79b4'>development
team</a> that the app should be assigned to. This is the same as setting
`DEVELOPMENT_TEAM` in Xcode.

Introduced in
<a href='//github.com/microsoft/react-native-test-app/releases/tag/0.9.7'>0.9.7</a>.

</td>
</tr>
<tr>
<td valign='baseline'><a name="macos.reactNativePath" />.reactNativePath</td>
<td>

Sets a custom path to React Native for macOS. Useful for when `require("react-native-macos")` does not return the desired path.

</td>
</tr>
<tr>
<td valign='baseline'><a name="windows" />windows</td>
<td>

Windows specific properties go here.

</td>
</tr>
<tr>
<td valign='baseline'><a name="windows.appxManifest" />.appxManifest</td>
<td>

Sets the path to your
<a href='https://docs.microsoft.com/en-us/uwp/schemas/appxpackage/appx-package-manifest'>app
package manifest</a>. If none is set, a default manifest will be provided.
Changes to this property will not be automatically be picked up; you need to
re-run `npx install-windows-test-app` to update the solution.

Introduced in
<a href='//github.com/microsoft/react-native-test-app/releases/tag/0.5.5'>0.5.5</a>.

</td>
</tr>
<tr>
<td valign='baseline'><a name="windows.certificateKeyFile" />.certificateKeyFile</td>
<td>

The path to the certificate to use. If specified, it will also enable package
signing. Changes to this property will not be automatically be picked up; you
need to re-run `npx install-windows-test-app` to update the solution.

Introduced in
<a href='//github.com/microsoft/react-native-test-app/releases/tag/1.1.0'>1.1.0</a>.

</td>
</tr>
<tr>
<td valign='baseline'><a name="windows.certificatePassword" />.certificatePassword</td>
<td>

The password for the private key in the certificate. Leave unset if no password.
Changes to this property will not be automatically be picked up; you need to
re-run `npx install-windows-test-app` to update the solution.

Introduced in
<a href='//github.com/microsoft/react-native-test-app/releases/tag/1.1.0'>1.1.0</a>.

</td>
</tr>
<tr>
<td valign='baseline'><a name="windows.certificateThumbprint" />.certificateThumbprint</td>
<td>

This value must match the thumbprint in the signing certificate, or be unset.
Changes to this property will not be automatically be picked up; you need to
re-run `npx install-windows-test-app` to update the solution.

Introduced in
<a href='//github.com/microsoft/react-native-test-app/releases/tag/1.1.0'>1.1.0</a>.

</td>
</tr>
</table>