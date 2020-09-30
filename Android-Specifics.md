Android is supported as of [v0.0.7](https://github.com/microsoft/react-native-test-app/releases/tag/0.0.7).

> **Contents**
> - [Dependencies](#dependencies)
> - [Custom Application ID](#custom-application-id)
> - [Flipper](#flipper)
> - [Manifest (`app.json`)](#manifest-appjson)

## Dependencies

- [Android Studio](https://developer.android.com/studio) 3.6 or later
  - Android SDK Platform 29
  - Android SDK Build-Tools 29.0.3
  - To install the required SDKs, go into **Preferences** ❭ **Appearance &
    Behavior** ❭ **System Settings** ❭ **Android SDK**.
- **[dev]** [Node](https://nodejs.org/) 12 LTS
- **[dev]** [Yarn](https://classic.yarnpkg.com/docs/install)

## Custom Application ID

**Deprecated:** _As of [0.2.7](https://github.com/microsoft/react-native-test-app/releases/tag/0.2.7), this method has been deprecated. You should now set your identifier in the [manifest](https://github.com/microsoft/react-native-test-app/wiki/Manifest-(app.json)#package) instead._

As of [0.1.25](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.25), you can set your own [application ID](https://developer.android.com/studio/build/application-id) by defining `TEST_APP_IDENTIFIER` inside `gradle.properties`:

```ini
# These properties are required to enable AndroidX for the test app.
android.useAndroidX=true
android.enableJetifier=true

TEST_APP_IDENTIFIER=com.contoso.MyTestApp
```

## Flipper

As of [0.1.13](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.13), [Flipper](https://fbflipper.com/) is enabled by default if you're on React Native 0.62 or greater. You don't have to make any changes locally. If you need to use a specific version or want to disable it, define `FLIPPER_VERSION` in your `gradle.properties`:

```ini
# These properties are required to enable AndroidX for the test app.
android.useAndroidX=true
android.enableJetifier=true

# To use Flipper 0.33.1:
FLIPPER_VERSION=0.33.1

# To disable Flipper, set it to `false` instead:
#FLIPPER_VERSION=false
```

## Manifest (`app.json`)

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