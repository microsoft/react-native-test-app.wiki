This page applies to:

| Android | iOS | macOS | visionOS |                            Windows                             |
| :-----: | :-: | :---: | :------: | :------------------------------------------------------------: |
|    ✗    |  ✗  |   ✗   |    ✗     | >=[0.2.0](/microsoft/react-native-test-app/releases/tag/0.2.0) |

## Dependencies

- Install development dependencies as described in the [React Native for Windows documentation](https://microsoft.github.io/react-native-windows/docs/rnw-dependencies)
  - Ensure that [Developer Mode](https://docs.microsoft.com/en-us/windows/uwp/get-started/enable-your-device-for-development) is enabled in Windows Settings app

## App Icons

To change your app icon, you first need a custom [app package manifest](#app-package-manifest). Use the [Manifest Designer](https://docs.microsoft.com/en-us/windows/apps/design/style/app-icons-and-logos#managing-app-icons-with-the-visual-studio-manifest-designer) to manage your icons.

You can read more about app icons in [App icons and logos](https://docs.microsoft.com/en-us/windows/apps/design/style/app-icons-and-logos).

## App Package Manifest

As of [0.5.5](/microsoft/react-native-test-app/releases/tag/0.5.5), you can set your own [package manifest](https://docs.microsoft.com/en-us/uwp/schemas/appxpackage/appx-package-manifest) with [`windows.appxManifest`](Manifest-(app.json)#windows.appxManifest):

```js
{
  ...
  "windows": {
    "appxManifest": "windows/Package.appxmanifest"
  }
}
```