## Prerequisites (Android only)

Please make sure you've installed everything listed under [prerequisites for Android](https://github.com/facebook/react-native/wiki/Building-from-source#prerequisites).

## Building From Source

Point your `package.json` to `react-native`'s master branch and make sure your dev dependencies also match. You can find the specific versions in `react-native`s [`package.json`](https://github.com/facebook/react-native/blob/master/package.json). At the time of writing, you would make the following changes:

```diff
diff --git a/example/package.json b/example/package.json
index e16f729..f6aa424 100644
--- a/example/package.json
+++ b/example/package.json
@@ -16,10 +16,12 @@
   },
   "devDependencies": {
     "@babel/core": "^7.0.0",
+    "@react-native-community/cli": "^4.10.0",
+    "@react-native-community/cli-platform-android": "^4.10.0",
+    "@react-native-community/cli-platform-ios": "^4.10.0",
     "mkdirp": "^0.5.1",
-    "react": "16.9.0",
-    "react-native": "0.61.5",
-    "react-native-macos": "0.61.39",
+    "react": "16.13.1",
+    "react-native": "facebook/react-native#master",
     "react-native-test-app": "../"
   }
 }
```

In your `gradle.properties`, uncomment the `ANDROID_NDK_VERSION` line:

```gradle
# These properties are required to enable AndroidX for the test app.
android.useAndroidX=true
android.enableJetifier=true

# Uncomment the line below if building react-native from source
ANDROID_NDK_VERSION=20.1.5948944
```

Finally, perform the steps you normally would to build the test apps:

```sh
yarn

# Android
# Open the `android` folder in Android Studio

# iOS
pod install --project-directory=ios
open ios/Example.xcworkspace
yarn start
```