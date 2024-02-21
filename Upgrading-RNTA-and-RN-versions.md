## Upgrading

One of the core features of `react-native-test-app` is taking away a lot of the pains related to the upgrade process. This goes both for when you need to update the version of `react-native-test-app` in your codebase, and when changing the React Native version of the example app (up or down, we [support many versions](https://github.com/microsoft/react-native-test-app/wiki#react-native-versions)).

Here is what you need to do to update successfully and with minimum hassle for both cases:

### Updating `react-native-test-app`

When changing the version of RNTA in your example's app, there are a few easy steps:
1. change the version in the example app `package.json`
1. run `yarn install` (or equivalent, ex. `npm install`)
1. run `yarn configure-test-app` (or equivalent, ex. `npm exec configure-test-app`)
1. with the help of a git diff tool, verify that all changes are correct: nothing significant or custom got overwritten, and remove any unnecessary files (ex. if you are iOS and Android only, remove any newly added references to Windows or macOS platforms).
1. run your newly upgraded test app and verify that everything works as expected

What `configure-test-app` does is basically re-generate a new project following the template for the version of RNTA you have bumped into: if the jump is significant we recommend you remove as little changes as possible, as it might be that we have introduced new quality of life improvements and because of that, there's less code you have to manually managed. In other words, if you see changes in a file but you don't remember changing anything yourself, try running the code. To better understand what this means, you can find an example of the outcome of upgrading from RNTA 2.x to 3.x in [this `react-native-menu`'s PR](https://github.com/react-native-menu/menu/pull/712).

### Updating `react-native` in the RNTA app

Updating `react-native` in a RNTA based app is in most cases very simple:
1. change the version of `react-native` in the example app `package.json`
1. run `yarn install` (or equivalent, ex. `npm install`)
1. run the test app again

In most cases, this is enough to see your test app working with the new version of RN; if some native-side tooling like gradle or cocoapods need to be changed to a specific version to work against that version of React Native, you should see a descriptive error message at build time, like so:
![image](https://github.com/microsoft/react-native-test-app/assets/16104054/0f3246a2-e6f6-46eb-8aec-e64e8c2d93a4)

You can handle those errors manually, or, as per the previous section, you could run `yarn configure-test-app` (or equivalent, ex. `npm exec configure-test-app`) and RNTA will take care of modifying all the right files accordingly.

On top of that, in case your example app has many dependencies (ex. on some other RN libraries), you might want to consider using [`align-deps`](https://microsoft.github.io/rnx-kit/docs/tools/align-deps) instead of manually changing the version in the `example` folder `package.json` (example command: `npx @rnx-kit/align-deps --requirements react-native@0.71 --write`), to ensure that all the dependencies are correctly set.