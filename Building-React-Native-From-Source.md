To build React Native from source, follow the instructions on the official React Native documentation: [How to Build from Source](https://reactnative.dev/contributing/how-to-build-from-source)

If you're hitting build failures in C++ code, try manually setting `ndkVersion` in [`node_modules/react-native/ReactAndroid/build.gradle.kts`](https://github.com/facebook/react-native/blob/7473f2e8e7c7606f6a56b575a292522e306286d9/packages/react-native/ReactAndroid/build.gradle.kts#L477C11-L477C11):

```diff
--- a/node_modules/react-native/ReactAndroid/build.gradle.kts
+++ b/node_modules/react-native/ReactAndroid/build.gradle.kts
@@ -473,9 +473,8 @@ android {
   if (rootProject.hasProperty("ndkPath") && rootProject.properties["ndkPath"] != null) {
     ndkPath = rootProject.properties["ndkPath"].toString()
   }
-  if (rootProject.hasProperty("ndkVersion") && rootProject.properties["ndkVersion"] != null) {
-    ndkVersion = rootProject.properties["ndkVersion"].toString()
-  }
+
+  ndkVersion = "26.0.10792818"

   compileOptions {
     sourceCompatibility = JavaVersion.VERSION_17
```