## Android

To build React Native from source, set `react.buildFromSource=true` in `gradle.properties`:

```diff
 #bridgelessEnabled=true

 # Uncomment the line below to build React Native from source.
-#react.buildFromSource=true
+react.buildFromSource=true

 # Version of Android NDK to build against.
 #ANDROID_NDK_VERSION=26.1.10909125
```

If you're interested in learning what this does, check out the documentation: [How to Build from Source](https://reactnative.dev/contributing/how-to-build-from-source)

If you're hitting build failures in C++ code, see [fix(android): fix `ndkVersion` is unset when building from source](https://github.com/facebook/react-native/pull/43131).