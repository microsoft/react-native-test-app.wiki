> **Contents**
> - [Manifest (`app.json`)](#manifest-appjson)
> - [Notifications](#notifications)
> - [Supported URL Schemes](#supported-url-schemes)

## Manifest (`app.json`)

On iOS, you can have native view controllers on the home screen by using their Objective-C names when declaring components (Swift classes can declare Objective-C names with the [`@objc`](https://docs.swift.org/swift-book/ReferenceManual/Attributes.html#objc) attribute):

```js
"components": {
  "RTAMyViewController": {
    "displayName": "App"
  }
}
```

## Notifications

Notifications are fired for the following events:

| Notification | Event |
| :----------- | :---- |
| `@"ReactTestAppDidInitializeNotification"` | `RCTBridge` has been successfully instantiated |
| `@"ReactTestAppSceneDidOpenURLNotification"` | `UISceneDelegate.scene(_:openURLContexts:)` |

See also [ReactTestApp-DevSupport.h](https://github.com/microsoft/react-native-test-app/blob/0.0.10/ios/ReactTestApp/Public/ReactTestApp-DevSupport.h) for the string literals that are used.

## Supported URL Schemes

- `linkedin`
- `ms-outlook`
- `ms-sfb`
- `msauth`
- `msauthv3`

Additional schemes can be added to [Info.plist](https://github.com/microsoft/react-native-test-app/blob/0.0.10/ios/ReactTestApp/Info.plist#L21).