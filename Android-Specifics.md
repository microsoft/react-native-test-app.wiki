> Android is supported as of [v0.0.7](https://github.com/microsoft/react-native-test-app/releases/tag/0.0.7).

**Contents**
- [Dependencies](#dependencies)
- [Custom Application ID](#custom-application-id)
- [Detox](#detox)
- [Fabric](#fabric)
- [Flipper](#flipper)
- [Signing Your App](#signing-your-app)
  - [Via the Manifest (`app.json`)](#via-the-manifest-appjson)
  - [Via Gradle](#via-gradle)
- [Using `Fragment`s](#using-fragments)

## Dependencies

- [Android Studio](https://developer.android.com/studio) 4.2 or later
  - Android SDK Platform 29
  - Android SDK Build-Tools 30.0.3
  - To install the required SDKs, go into **Preferences** ❭ **Appearance &
    Behavior** ❭ **System Settings** ❭ **Android SDK**.
- **[dev]** [Node](https://nodejs.org/) 12 LTS
- **[dev]** [Yarn](https://classic.yarnpkg.com/docs/install)

## Custom Application ID

**Deprecated:** _As of [0.2.7](https://github.com/microsoft/react-native-test-app/releases/tag/0.2.7), this method has been deprecated. You should now set your identifier in the [manifest](Manifest-(app.json)#android.package) instead._

As of [0.1.25](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.25), you can set your own [application ID](https://developer.android.com/studio/build/application-id) by defining `TEST_APP_IDENTIFIER` inside `gradle.properties`:

```ini
# These properties are required to enable AndroidX for the test app.
android.useAndroidX=true
android.enableJetifier=true

TEST_APP_IDENTIFIER=com.contoso.MyTestApp
```

## Detox

As of [Detox](https://github.com/wix/Detox) 17.x, follow the [Android setup guide](https://github.com/wix/Detox/blob/17.13.0/docs/Introduction.Android.md) until you get to step 3. Open your `android/build.gradle` and add this section:

```gradle
allprojects {
    repositories {
        maven {
            url("$rootDir/../../node_modules/detox/Detox-android")
        }
    }
    afterEvaluate { project ->
        def androidExtension = project.extensions.findByName('android')
        if (androidExtension != null && project.name == 'app') {
            androidExtension.defaultConfig {
                ndk {
                    abiFilters 'arm64-v8a', 'x86', 'x86_64'
                }
            }

            androidExtension.sourceSets.androidTest.java.srcDirs += <path to source set with DetoxTest class>

            project.dependencies {
                androidTestImplementation('com.wix:detox:+')
            }
        }
    }
}
```

Replace the path to the source set that includes the `DetoxTest.java` class you created in [step 5](https://github.com/wix/Detox/blob/17.13.0/docs/Introduction.Android.md#5-create-a-detox-test-class). If your `build.gradle` is in `example/android` and the class is stored in `example/android/app/src/androidTest/java/com/microsoft/reacttestapp/DetoxTest.java`, you should use `"$rootDir/app/src/androidTest/java"`.

You can skip steps 4, 6-8.

## Fabric

As of [v1.2.0](https://github.com/microsoft/react-native-test-app/releases/tag/1.2.0), you can enable Fabric if you're on React Native 0.68 or greater. Add `USE_FLIPPER=1` to your `gradle.properties`:

```diff
 # These properties are required to enable AndroidX for the test app.
 android.useAndroidX=true
 android.enableJetifier=true

 #FLIPPER_VERSION=0.125.0

+# Enable Fabric at runtime.
+USE_FABRIC=1

 # Uncomment the line below if building react-native from source
 #ANDROID_NDK_VERSION=21.4.7075529
```

Note that Fabric is still experimental. You can find more information in the [documentation](https://reactnative.dev/docs/next/new-architecture-app-renderer-android).

## Flipper

As of [0.1.13](https://github.com/microsoft/react-native-test-app/releases/tag/0.1.13), [Flipper](https://fbflipper.com/) is enabled by default if you're on React Native 0.62 or greater. You don't have to make any changes locally. If you need to use a specific version or want to disable it, define `FLIPPER_VERSION` in your `gradle.properties`:

```diff
 # These properties are required to enable AndroidX for the test app.
 android.useAndroidX=true
 android.enableJetifier=true

+# To use Flipper 0.33.1:
+FLIPPER_VERSION=0.33.1

 # To disable Flipper, set it to `false` instead:
 #FLIPPER_VERSION=false
```

## Signing Your App

There are a couple of ways to configure
[signing](https://developer.android.com/studio/publish/app-signing) in the
Android test app.

### Via the Manifest (`app.json`)

The JSON schema follows the Gradle DSL very closely. Below is what one would add
for the debug and release flavors:

```js
{
  ...
  "android": {
    "signingConfigs": {
      "debug": {                        // optional
        "keyAlias": "androiddebugkey",  // optional, defaults to "androiddebugkey"
        "keyPassword": "android",       // optional, defaults to "android
        "storeFile": "debug.keystore",  // required
        "storePassword": "android"      // optional, defaults to "android
      },
      "release": {                      // optional
        "keyAlias": "androiddebugkey",  // optional, defaults to "androiddebugkey"
        "keyPassword": "android",       // optional, defaults to "android
        "storeFile": "debug.keystore",  // required
        "storePassword": "android"      // optional, defaults to "android
      }
    }
  }
}
```

### Via Gradle

You can add signing configurations by retrieving the `android` extension, e.g.:

```gradle
allprojects {
    afterEvaluate { project ->
        def androidExt = project.extensions.findByName("android")
        if (androidExt != null && project.name == "app") {
            androidExt.signingConfigs {
                test {
                    keyAlias "androiddebugkey"
                    keyPassword "android"
                    storeFile file("debug.keystore")
                    storePassword "android"
                }
            }

            androidExt.buildTypes.release.signingConfig = androidExt.signingConfigs.test
            androidExt.testBuildType = "release"
        }
    }
}
```

## Using `Fragment`s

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
