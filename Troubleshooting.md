## Invalid `Podfile` file: undefined method `[]' for nil:NilClass

This can occur if your package is iOS specific, i.e. it contains no `ios` folder with an Xcode project. `react-native config` cannot detect your package if this is missing. We can work around it by adding a dummy project to `react-native.config.js` at the root of the package:

```js
module.exports = {
  project: {
    ios: {
      project: "ReactTestApp-Dummy.xcodeproj",
    },
  },
};
```