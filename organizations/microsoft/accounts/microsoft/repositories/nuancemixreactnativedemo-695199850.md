# microsoft/NuanceMixReactNativeDemo

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/NuanceMixReactNativeDemo](https://github.com/microsoft/NuanceMixReactNativeDemo)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/NuanceMixReactNativeDemo/blob/main/README.md)
- README blob SHA: 5b9d9cd40cb48fe41aa54e4d482e9605f70f6729
- README bytes captured: 16354
- README truncated at capture limit: False
- Repository ID: 695199850
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample react-native project to show usage of the react-native-nuance-mix NPM plugin

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T14:37:23+00:00

### Short excerpt (up to 300 words)

> @ms-cleblanc ➜ /workspaces/NuanceMixReactNativeDemo (main) @cleblanc-nuance ➜ /workspaces/NuanceMixReactNativeDemo (main)

### README headings

- mix-react-native-mobile
- Use google codespaces to develop for iOS and Android with the NuanceMixReactNativeDemo and react-native-nuance-mix
- You will want to clone the NPM plugin react-native-nuance-mix first so setup access for codespaces to the private repo
- Clone the private react-native-nuance-mix repo
- There is a dependency on libopus for the Android client so copy those files over
- To make life easier you can modify your codespaces git info as shown below
- git ls-files --others --exclude-from=.git/info/exclude
- Lines that start with '#' are comments.
- For a project mostly in C, the following would be a good set of
- exclude patterns (uncomment them if you want to use them):
- *.[oa]
- *~
- Now add your Mix credentials
- Run `yarn install` to install the node_modules and add cli tools to your path
- For convenience add this to the end of your codespace .bashrc
- Build a demo client for your testing, you will want to specify your dialog context tag in either the `params.nlu.json` file or in the App.js that's calling the NuanceMixChat component
- Check expo build queue and process here [ free tier 8-/ ]
- Click the link on your handset, or use the QR code to install the dev client (native code)
- The run your dev application with expo. The QR codes below represent the App.js and javascript components you're developing
- To Learn more about the native code see the README.md in ./NuanceMixReactNativeDemo/react-native-nuance-mix
- The Android and iOS native code is in the react-native-nuance-mix folder is implemented in Java and Objective-C respectively
- The components provided by the native plugin react-native-nuance-mix are used in the App.js file in the root of the project.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Run `yarn install` to install the node_modules and add cli tools to your path

> @ms-cleblanc ➜ /workspaces/NuanceMixReactNativeDemo (main)

### Architecture and design: The run your dev application with expo. The QR codes below represent the App.js and javascript components you're developing

> @cleblanc-nuance ➜ /workspaces/NuanceMixReactNativeDemo (main)

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 15,977 |
| Java | 9,068 |
| Ruby | 3,723 |
| Objective-C++ | 3,035 |
| Objective-C | 327 |
| Swift | 113 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @babel/core, eas-cli, expo, expo-dev-client, expo-splash-screen, expo-status-bar, ngrok, nuance-mix, react, react-native, react-native-animated-progress, react-native-permissions, react-native-progress, react-native-render-html, react-native-svg, react-native-vector-icons, react-native-webview
- android/build.gradle (capture: captured)
- android/app/build.gradle (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-06-11T16:55:20Z
- Last pushed: 2023-10-21T02:28:31Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/NuanceMixReactNativeDemo)
- [README](https://github.com/microsoft/NuanceMixReactNativeDemo/blob/main/README.md)
- [Issues](https://github.com/microsoft/NuanceMixReactNativeDemo/issues)
- [Releases](https://github.com/microsoft/NuanceMixReactNativeDemo/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
