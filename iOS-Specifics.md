> **Contents**
> - [Notifications](#notifications)
> - [Supported URL Schemes](#supported-url-schemes)

## Notifications

Notifications are fired for the following events:

| Notification | Event |
| :----------- | :---- |
| `@"ReactTestAppDidInitializeNotification"` | `RCTBridge` has been successfully instantiated |
| `@"ReactTestAppSceneDidOpenURLNotification"` | `UIWindowSceneDelegate.scene(_:openURLContexts:)` |

See also [ReactTestApp-DevSupport.h](https://github.com/microsoft/react-native-test-app/blob/0.0.10/ios/ReactTestApp/Public/ReactTestApp-DevSupport.h) for the string literals that are used.

## Supported URL Schemes

- `linkedin`
- `ms-outlook`
- `ms-sfb`
- `msauth`
- `msauthv3`

Additional schemes can be added to [Info.plist](https://github.com/microsoft/react-native-test-app/blob/0.0.10/ios/ReactTestApp/Info.plist#L21).