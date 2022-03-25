**Contents**
- [Properties](#properties)
  - [bundleRoot](#bundleRoot)
  - [singleApp](#singleApp)
  - [components](#components)
    - [[Android] Adding Fragments](#android-adding-fragments)
    - [[iOS, macOS] Adding View Controllers](#ios-macos-adding-view-controllers)
  - [resources](#resources)
  - [android](#android)
    - [package](#android.package)
    - [signingConfigs](#android.signingConfigs)
  - [ios](#ios)
    - [bundleIdentifier](#ios.bundleIdentifier)
    - [codeSignEntitlements](#ios.codeSignEntitlements)
    - [codeSignIdentity](#ios.codeSignIdentity)
    - [developmentTeam](#ios.developmentTeam)
    - [reactNativePath](#ios.reactNativePath)
  - [macos](#macos)
    - [bundleIdentifier](#macos.bundleIdentifier)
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

| Property | Description |
| :- | :- |
| <a name="bundleRoot" />bundleRoot | Specifies the root of the bundle file name. E.g., if the bundle file is `index.[platform].bundle`, `index` is the bundle root.<br /><br />Defaults to `index` and `main`.<br /><br />When set, the test app will look for the following files on startup:<br /><br />• `myRoot.[platform].jsbundle`<br />• `myRoot.[platform].bundle`<br />• `myRoot.native.jsbundle`<br />• `myRoot.native.bundle`<br />• `myRoot.jsbundle`<br />• `myRoot.bundle`<br /><br />Introduced in <a href='//github.com/microsoft/react-native-test-app/releases/tag/0.9.0'>0.9.0</a>. |
| <a name="singleApp" />singleApp | In single-app mode, the component with the specified slug gets launched automatically, essentially behaving as a normal app.<br /><br />Defaults to multi-app mode.<br /><br />For more details, see [its dedicated page](Single-app-Mode).<br /><br />Introduced in <a href='//github.com/microsoft/react-native-test-app/releases/tag/1.3.0'>1.3.0</a>. |
| <a name="components" />components | All components that should be accessible from the home screen should be declared under this property. Each component must have `appKey` set, i.e. the name that you passed to `AppRegistry.registerComponent`.<br /><br /><pre lang='javascript'>AppRegistry.registerComponent('Example', () => Example);</pre>For each entry, you can declare additional (optional) properties:<br /><br /><pre>{<br />  "components": [<br />    {<br />      // The app key passed to `AppRegistry.registerComponent()`<br />      "appKey": "Example",<br /><br />      // [Optional] Name to be displayed on home screen<br />      "displayName": "App",<br /><br />      // [Optional] Properties that should be passed to your component<br />      "initialProperties": {},<br /><br />      // [Optional] The style in which to present your component.<br />      // Valid values are: "modal"<br />      "presentationStyle": "",<br /><br />      // [Optional] URL slug that uniquely identifies this component. Used for deep linking.<br />      "slug": ""<br />    }<br />  ]<br />}<br /></pre><br /><a name='android-adding-fragments' />**[Android] Adding Fragments**<br /><br />On Android, you can add fragments to the home screen by using their fully qualified class names, e.g. `com.example.app.MyFragment`, as app key:<br /><br /><pre>"components": [<br />  {<br />    "appKey": "com.example.app.MyFragment",<br />    "displayName": "App"<br />  }<br />]<br /></pre>If you need to get the `ReactNativeHost` instance within `MyFragment`, you can request it as a service from the context:<br /><br /><pre>@Override<br />@SuppressLint("WrongConstant")<br />public void onAttach(@NonNull Context context) {<br />    super.onAttach(context);<br /><br />    ReactNativeHost reactNativeHost = (ReactNativeHost)<br />        context.getSystemService("service:reactNativeHostService");<br />    ReactInstanceManager reactInstanceManager = reactNativeHost.getReactInstanceManager();<br />}<br /></pre><br /><a name='ios-macos-adding-view-controllers' />**[iOS, macOS] Adding View Controllers**<br /><br />On iOS/macOS, you can have native view controllers on the home screen by using their Objective-C names as app key (Swift classes can declare Objective-C names with the <a href='https://docs.swift.org/swift-book/ReferenceManual/Attributes.html#objc'>`@objc`</a> attribute):<br /><br /><pre>"components": [<br />  {<br />    "appKey": "RTAMyViewController",<br />    "displayName": "App"<br />  }<br />]<br /></pre>The view controller must implement an initializer that accepts a `RCTBridge` instance:<br /><br /><pre lang='objective-c'>- (nonnull instancetype)initWithBridge:(nonnull RCTBridge *)bridge;</pre> |
| <a name="resources" />resources | Here you should declare all resources that should be bundled with the app. The property can be a list of paths to resources:<br /><pre>"resources": [<br />  "dist/assets",<br />  "dist/main.jsbundle"<br />]<br /></pre>Or you can declare platform specific resources using platform names as key:<br /><pre>"resources": {<br />  "android": [<br />    "dist/res",<br />    "dist/main.android.jsbundle"<br />  ],<br />  "ios": [<br />    "dist/assets",<br />    "dist/main.ios.jsbundle"<br />  ],<br />  "macos": [<br />    "dist/assets",<br />    "dist/main.macos.jsbundle"<br />  ],<br />  "windows": [<br />    "dist/assets",<br />    "dist/main.windows.bundle"<br />  ]<br />}<br /></pre>A path must be relative to the path of `app.json`, and can point to both a file or a directory. |
| <a name="android" />android | Android specific properties go here. |
| <a name="android.package" />.package | Use this property to set the <a href='https://developer.android.com/studio/build/application-id'>application ID</a> of the APK. The value is set to `applicationId` in `build.gradle`. |
| <a name="android.signingConfigs" />.signingConfigs | Use this to set the <a href='https://developer.android.com/studio/publish/app-signing'>signing configurations</a> for the app.<br /><br />The JSON schema follows the Gradle DSL very closely. Below is what one would add for the debug and release flavors:<br /><br /><pre>{<br />  "android": {<br />    "signingConfigs": {<br />      "debug": {                          // optional<br />        "keyAlias": "androiddebugkey",    // optional, defaults to "androiddebugkey"<br />        "keyPassword": "android",         // optional, defaults to "android<br />        "storeFile": "debug.keystore",    // required<br />        "storePassword": "android"        // optional, defaults to "android<br />      },<br />      "release": {                        // optional<br />        "keyAlias": "androiddebugkey",    // optional, defaults to "androiddebugkey"<br />        "keyPassword": "android",         // optional, defaults to "android<br />        "storeFile": "release.keystore",  // required<br />        "storePassword": "android"        // optional, defaults to "android<br />      }<br />    }<br />  }<br />}<br /></pre>Introduced in <a href='//github.com/microsoft/react-native-test-app/releases/tag/0.11.0'>0.11.0</a>. |
| ..debug | Use this property for the debug signing config for the app. The value `storeFile` is required. Android defaults will be provided for other properties. |
| ...keyAlias | Use this property to specify the alias of key to use in the store |
| ...keyPassword | Use this property to specify the password of key in the store |
| ...storeFile | Use this property to specify the relative file path to the key store file |
| ...storePassword | Use this property to specify the password of the key store |
| ..release | Use this property for the release signing config for the app. The value `storeFile` is required. Android defaults will be provided for other properties. |
| ...keyAlias | Use this property to specify the alias of key to use in the store |
| ...keyPassword | Use this property to specify the password of key in the store |
| ...storeFile | Use this property to specify the relative file path to the key store file |
| ...storePassword | Use this property to specify the password of the key store |
| <a name="ios" />ios | iOS specific properties go here. |
| <a name="ios.bundleIdentifier" />.bundleIdentifier | Use this property to set the bundle identifier of the final app bundle. This is the same as setting `PRODUCT_BUNDLE_IDENTIFIER` in Xcode. |
| <a name="ios.codeSignEntitlements" />.codeSignEntitlements | Specifies the path to a custom <a href='https://developer.apple.com/documentation/bundleresources/entitlements'>Entitlements</a> file. The path should be relative to `app.json`. This is the same as setting `CODE_SIGN_ENTITLEMENTS` in Xcode.<br /><br />Introduced in <a href='//github.com/microsoft/react-native-test-app/releases/tag/0.9.7'>0.9.7</a>. |
| <a name="ios.codeSignIdentity" />.codeSignIdentity | Sets the <a href='https://developer.apple.com/library/archive/documentation/Security/Conceptual/CodeSigningGuide/Procedures/Procedures.html#//apple_ref/doc/uid/TP40005929-CH4-SW1'>code signing identity</a> to use when signing code. This is the same as setting `CODE_SIGN_IDENTITY` in Xcode.<br /><br />Introduced in <a href='//github.com/microsoft/react-native-test-app/releases/tag/0.9.7'>0.9.7</a>. |
| <a name="ios.developmentTeam" />.developmentTeam | Sets the <a href='https://help.apple.com/xcode/mac/current/#/dev23aab79b4'>development team</a> that the app should be assigned to. This is the same as setting `DEVELOPMENT_TEAM` in Xcode.<br /><br />Introduced in <a href='//github.com/microsoft/react-native-test-app/releases/tag/0.9.7'>0.9.7</a>. |
| <a name="ios.reactNativePath" />.reactNativePath | Sets a custom path to React Native. Useful for when `require("react-native")` does not return the desired path. |
| <a name="macos" />macos | macOS specific properties go here. |
| <a name="macos.bundleIdentifier" />.bundleIdentifier | Use this property to set the bundle identifier of the final app bundle. This is the same as setting `PRODUCT_BUNDLE_IDENTIFIER` in Xcode. |
| <a name="macos.codeSignEntitlements" />.codeSignEntitlements | Specifies the path to a custom <a href='https://developer.apple.com/documentation/bundleresources/entitlements'>Entitlements</a> file. The path should be relative to `app.json`. This is the same as setting `CODE_SIGN_ENTITLEMENTS` in Xcode.<br /><br />Introduced in <a href='//github.com/microsoft/react-native-test-app/releases/tag/0.9.7'>0.9.7</a>. |
| <a name="macos.codeSignIdentity" />.codeSignIdentity | Sets the <a href='https://developer.apple.com/library/archive/documentation/Security/Conceptual/CodeSigningGuide/Procedures/Procedures.html#//apple_ref/doc/uid/TP40005929-CH4-SW1'>code signing identity</a> to use when signing code. This is the same as setting `CODE_SIGN_IDENTITY` in Xcode.<br /><br />Introduced in <a href='//github.com/microsoft/react-native-test-app/releases/tag/0.9.7'>0.9.7</a>. |
| <a name="macos.developmentTeam" />.developmentTeam | Sets the <a href='https://help.apple.com/xcode/mac/current/#/dev23aab79b4'>development team</a> that the app should be assigned to. This is the same as setting `DEVELOPMENT_TEAM` in Xcode.<br /><br />Introduced in <a href='//github.com/microsoft/react-native-test-app/releases/tag/0.9.7'>0.9.7</a>. |
| <a name="macos.reactNativePath" />.reactNativePath | Sets a custom path to React Native for macOS. Useful for when `require("react-native-macos")` does not return the desired path. |
| <a name="windows" />windows | Windows specific properties go here. |
| <a name="windows.appxManifest" />.appxManifest | Sets the path to your <a href='https://docs.microsoft.com/en-us/uwp/schemas/appxpackage/appx-package-manifest'>app package manifest</a>. If none is set, a default manifest will be provided. Changes to this property will not be automatically be picked up; you need to re-run `yarn install-windows-test-app` to update the solution.<br /><br />Introduced in <a href='//github.com/microsoft/react-native-test-app/releases/tag/0.5.5'>0.5.5</a>. |
| <a name="windows.certificateKeyFile" />.certificateKeyFile | The path to the certificate to use. If specified, it will also enable package signing. Changes to this property will not be automatically be picked up; you need to re-run `yarn install-windows-test-app` to update the solution.<br /><br />Introduced in <a href='//github.com/microsoft/react-native-test-app/releases/tag/1.1.0'>1.1.0</a>. |
| <a name="windows.certificatePassword" />.certificatePassword | The password for the private key in the certificate. Leave unset if no password. Changes to this property will not be automatically be picked up; you need to re-run `yarn install-windows-test-app` to update the solution.<br /><br />Introduced in <a href='//github.com/microsoft/react-native-test-app/releases/tag/1.1.0'>1.1.0</a>. |
| <a name="windows.certificateThumbprint" />.certificateThumbprint | This value must match the thumbprint in the signing certificate, or be unset. Changes to this property will not be automatically be picked up; you need to re-run `yarn install-windows-test-app` to update the solution.<br /><br />Introduced in <a href='//github.com/microsoft/react-native-test-app/releases/tag/1.1.0'>1.1.0</a>. |