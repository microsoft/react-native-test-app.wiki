In single-app mode, a component is launched automatically, essentially behaving like a normal app.

The differences can be summed up in the table below:

| Feature                        | Multi-app | Single-app (debug) | Single-app (release) |
| :----------------------------- | :-------: | :----------------: | :------------------: |
| Launch component automatically |     𐄂     |         ✓          |          ✓           |
| Component picker               |     ✓     |         𐄂          |          𐄂           |
| React dev menu                 |     ✓     |         ✓          |          𐄂           |
| Auto-detect components         |     ✓     |         𐄂          |          𐄂           |

## Enable Single-app Mode

To enable single-app mode, first assign a unique slug to your target component, then set `singleApp` to the slug. For instance, to launch the component `example-app`:

```diff
 {
   "$schema": "https://raw.githubusercontent.com/microsoft/react-native-test-app/trunk/schema.json",
   "name": "Example",
   "displayName": "Example",
+  "singleApp": "example-app",
   "components": [
     {
       "appKey": "Example",
       "displayName": "App",
+      "slug": "example-app"
     },
     {
       "appKey": "Example",
       "displayName": "App (modal)",
       "presentationStyle": "modal"
     }
   ],
   "resources": {
     ...
   }
 }
```

Save and regenerate your project (`pod install` on iOS/macOS or `yarn install-windows-test-app` on Windows), then build your app.

## Change Application/Bundle ID

- Android: [android.package](Manifest-(app.json)#android.package)
- iOS: [ios.bundleIdentifier](Manifest-(app.json)#ios.bundleIdentifier)
- macOS: [macos.bundleIdentifier](Manifest-(app.json)#macos.bundleIdentifier)
- Windows: [windows.appxmanifest](Manifest-(app.json)#windows.appxmanifest)

## Configure Signing Certificates

- Android: [android. signingConfigs](Manifest-(app.json)#android. signingConfigs)
- iOS: [ios.codeSignEntitlements](Manifest-(app.json)#ios.codeSignEntitlements)
- macOS: [macos.codeSignEntitlements](Manifest-(app.json)#macos.codeSignEntitlements)
- Windows: [windows.certificateKeyFile](Manifest-(app.json)#windows.certificateKeyFile)