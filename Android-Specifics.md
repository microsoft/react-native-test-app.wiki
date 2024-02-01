> [!NOTE]
>
> Android is supported as of [v0.0.7](https://github.com/microsoft/react-native-test-app/releases/tag/0.0.7).

**Contents**
- [Dependencies](#dependencies)
- [Custom Application ID](#custom-application-id)
- [Detox](#detox)
- [Kotlin](#kotlin)
- [New Architecture (previously Fabric, TurboModule, or Bridgeless)](#new-architecture-previously-fabric-turbomodule-or-bridgeless)
- [Signing Your App](#signing-your-app)
  - [Via the Manifest (`app.json`)](#via-the-manifest-appjson)
  - [Via Gradle](#via-gradle)
- [Using `Fragment`s](#using-fragments)
- [Flipper (deprecated as of 3.0)](#flipper-deprecated-as-of-30)

## Dependencies

- [Android Studio](https://developer.android.com/studio)
  - Android SDK Platform 29
  - Android SDK Build-Tools 30.0.3
  - To install the required SDKs, go into **Preferences** ❭ **Appearance &
    Behavior** ❭ **System Settings** ❭ **Android SDK**.
- **[dev]** [Node](https://nodejs.org/) 14 LTS
- **[dev]** [Yarn](https://classic.yarnpkg.com/docs/install)

## Custom Application ID

You can set your own application identifier in the [manifest](Manifest-(app.json)#android.package).

```diff
 {
   "$schema": "https://raw.githubusercontent.com/microsoft/react-native-test-app/trunk/schema.json",
   "name": "Example",
   "displayName": "Example",
   "components": [...],
+  "android": {
+    "package": "com.contoso.Example"
+  },
   "resources": {...}
 }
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

## Kotlin

As of [1.6.5](https://github.com/microsoft/react-native-test-app/releases/tag/1.6.5), you can specify the Kotlin version to build against in `gradle.properties`:

```diff
 #ANDROID_NDK_VERSION=26.1.10909125

 # Version of Kotlin to build against.
-#KOTLIN_VERSION=1.8.22
+KOTLIN_VERSION=1.8.22
```

## New Architecture (previously Fabric, TurboModule, or Bridgeless)

You can enable New Architecture if you're on React Native 0.71 or greater. Bridgeless mode can be enabled starting from 0.73.

Add `newArchEnabled=true` to your `gradle.properties`:

```diff
 # to write custom TurboModules/Fabric components OR use libraries that
 # are providing them.
 # Note that this is incompatible with web debugging.
-#newArchEnabled=true
+newArchEnabled=true
 #bridgelessEnabled=true

 # Uncomment the line below if building react-native from source
```

Additionally, you can enable bridgeless mode with `bridgelessEnabled=true`.

Make sure that your `build.gradle` is up-to-date:

```gradle
buildscript {
    def androidTestAppDir = "../node_modules/react-native-test-app/android"
    apply(from: "${androidTestAppDir}/dependencies.gradle")

    repositories {
        mavenCentral()
        google()
    }

    dependencies {
        getReactNativeDependencies().each { dependency ->
            classpath(dependency)
        }
    }
}
```

> [!WARNING]
>
> Note that New Architecture is still experimental. You can find more information in the [documentation](https://reactnative.dev/docs/next/the-new-architecture/landing-page).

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

## Flipper (deprecated as of 3.0)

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