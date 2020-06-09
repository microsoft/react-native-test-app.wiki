> **Contents**
> - [CocoaPods](#cocoapods)
> - [Manifest (`app.json`)](#manifest-appjson)
> - [Notifications](#notifications)
> - [Supported URL Schemes](#supported-url-schemes)

## CocoaPods

Additional dependencies can be added for any of the three targets, `app`, `tests`, and `ui_tests`, by passing a block to `use_test_app!`:

```ruby
require_relative '../node_modules/react-native-test-app/test_app.rb'

workspace 'Example.xcworkspace'

use_test_app! do |target|
  target.app do
    pod 'AFNetworking', '~> 2.6'
    pod 'ORStackView', '~> 3.0'
    pod 'SwiftyJSON', '~> 2.3'
  end
  target.tests do
    pod 'Example-Tests', :path => '..'
  end
  target.ui_tests do
    pod 'Example-UITests', :path => '..'
  end
end
```

## Manifest (`app.json`)

On iOS/macOS, you can have native view controllers on the home screen by using their Objective-C names when declaring components (Swift classes can declare Objective-C names with the [`@objc`](https://docs.swift.org/swift-book/ReferenceManual/Attributes.html#objc) attribute):

```js
"components": [
  {
    "appKey": "RTAMyViewController",
    "displayName": "App"
  }
]
```

## Notifications

Notifications are fired for the following events:

| Notification | Event |
| :----------- | :---- |
| `@"ReactTestAppDidInitializeNotification"` | `RCTBridge` has been successfully instantiated |
| `@"ReactTestAppSceneDidOpenURLNotification"` | `UISceneDelegate.scene(_:openURLContexts:)` |

See also [ReactTestApp-DevSupport.h](https://github.com/microsoft/react-native-test-app/blob/0.1.3/ios/ReactTestApp/Public/ReactTestApp-DevSupport.h) for the string literals that are used.

## Supported URL Schemes

- `linkedin`
- `ms-outlook`
- `ms-sfb`
- `msauth`
- `msauthv3`

Additional schemes can be added to [Info.plist](https://github.com/microsoft/react-native-test-app/blob/0.1.3/ios/ReactTestApp/Info.plist#L21).
