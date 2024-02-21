## Upgrading

One of the core features of `react-native-test-app` is taking away a lot of the pains related to the upgrade process. This goes both for when you need to update the version of `react-native-test-app` in your codebase, and when changing the React Native version of the example app (up or down, we [support many versions](https://github.com/microsoft/react-native-test-app/wiki#react-native-versions)).

Here is what you need to do to update successfully and with minimum hassle for both cases:

### Updating `react-native-test-app`

When changing the version of RNTA in your example's app, there are a few easy steps:
1. change the version in the example app `package.json`
1. run `yarn install` (or equivalent, ex. `npm install`)
1. run `yarn configure-test-app` (or equivalent, ex. `npm exec configure-test-app`)
1. with the help of a git diff tool, verify that all changes are correct: nothing significant or custom got overwritten, and remove any unnecessary files (ex. if you are iOS and Android only, remove any newly added references to windows or macos platforms.
1. run your newly upgraded test app and verify that everything works as expected

What `configure-test-app` does is basically re-generate a new project following the template for the version of RNTA you have bumped into: if the jump is significant we recommend you remove as little changes as possible, as it might be that we have introduced new quality of life improvements and because of that, there's less code you have to manually managed. In other words, if you see changes in a file but you don't remember changing anything yourself, try running the code. To better understand what this means, you can find an example of the outcome of upgrading from RNTA 2.x to 3.x in [this `react-native-menu`'s PR](https://github.com/react-native-menu/menu/pull/712).

### Updating `react-native` in the RNTA app

TODO
