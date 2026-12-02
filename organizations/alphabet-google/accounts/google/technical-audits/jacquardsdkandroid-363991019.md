# google/JacquardSDKAndroid

- Company: Alphabet (Google)
- GitHub account: [google](https://github.com/google)
- Repository: https://github.com/google/JacquardSDKAndroid
- Default branch inspected: main
- Repository ID: 363991019
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/package configuration and selected relevant implementation files inspected; no build, tests, device/runtime integration, cloud operation or deployment executed.
- Confidence: high for README/source-described features; medium for environment/dependency interpretation.

## Project purpose

JacquardSDKAndroid is an Android SDK for integrating interactions with compatible Google Jacquard Tag wearable products into Android applications. It exposes Bluetooth Low Energy scanning/connection, gesture and touch events, haptic/LED controls, sensor data collection and device firmware/module-management APIs.

## Why this project is used

Android developers use the SDK to build companion experiences for supported Jacquard products, allowing their apps to respond to tag gestures and device state, trigger haptic or LED feedback, collect motion data and manage compatible tag firmware.

## Core features

- **BLE scanning and pairing:** JacquardManager initializes the SDK, scans for advertised Jacquard Tags, connects by Bluetooth address and provides connection-state signals; the sample app includes a scan/connect workflow.
- **Gesture and interaction notifications:** The command API includes gesture and continuous-touch notification subscriptions; the sample GestureViewModel subscribes to gesture events and updates the UI.
- **Haptic and LED controls:** The SDK provides HapticCommand and PlayLedPatternCommand APIs for sending haptic patterns and timed RGB LED frames to a connected tag/component.
- **IMU and data-collection streaming:** StartImuStreamingCommand starts device IMU data collection; ConnectedJacquardTag raw-data signals expose the emitted IMU stream. Device data-collection status is validated, including low-battery/low-storage states.
- **Firmware and module updates:** DfuManager can check for tag firmware and loadable module updates, apply updates, execute or stop an update and publish firmware-update state changes.
- **Device commands and state:** The SDK includes commands for battery status, device info, configuration, rename, module loading/unloading, touch mode, IMU session operations and other tag functions.
- **Serialized BLE command queue:** BleQueue serializes Bluetooth GATT commands, ensures only one command is active at a time and advances the queue when a response completes.
- **Android sample application:** The sample demonstrates tag discovery, pairing, gesture events, haptic requests and firmware-update progress using Android/Kotlin view models.

## Technology stack

- Languages: Java (SDK implementation), Kotlin (sample app), Gradle build scripts, Protocol Buffers
- Frameworks/libraries: Android SDK; AndroidX AppCompat; Bluetooth Low Energy APIs; Google Jacquard protocol/protobuf messages; Custom Signal/reactive event API
- Dependencies: AndroidX AppCompat 1.3.1, AutoValue 1.7.4, Gson 2.8.7, Guava 30.1-android, protobuf-java 3.21.1, Retrofit 2.9.0, Moshi converter 2.9.0, AutoValue Gson runtime/annotation processors
- Build/package tools: Gradle; Android Gradle Plugin 4.1.2 (top-level SDK build); Maven Publish plugin; Android Gradle Plugin module configuration
- Runtimes: Android API 23 or later; Java 8 source/target compatibility in the SDK module
- Databases/storage: Not established / not applicable
- Infrastructure: Jacquard API cloud endpoint for firmware-update workflows; Bluetooth LE connection to a compatible Jacquard Tag
- Platforms: Android devices API 23+; Supported Jacquard products listed by README: Levi's Trucker Jacket, Samsonite Konnect-i backpack and Saint Laurent Cit-e Backpack

## Setup and usage

- The README requires Android 6.0/API 23 or later and a Jacquard Tag included with a supported Jacquard product.
- Open the `sample` directory in Android Studio and build/run the sample app on an Android device with Bluetooth support and the required Bluetooth permissions.
- To enable firmware updating, obtain a Jacquard API key under the published cloud API terms and configure `ApiKey` in `sample/gradle.properties`. The sample's Places demo can additionally use a Google Maps API key.
- The SDK module publishes a Maven artifact with group `com.google.jacquard` and artifact `jacquard-sdk`; use the published artifact or include the SDK module as documented.
- README, Gradle configuration, JacquardManager API/implementation, BLE queue, firmware-update manager, LED/IMU command classes and scan/gesture/haptics sample view models were inspected; no Gradle build, hardware pairing, firmware operation or sensor session was executed.

## Limitations and caveats

- The SDK requires a compatible physical Jacquard Tag and supported product; it is not a general-purpose Bluetooth peripheral SDK.
- Bluetooth permissions, supported Android API level and device pairing are prerequisites; firmware updates additionally require a Jacquard API key and network access to the cloud firmware service.
- The checked-in build configuration is dated (Android Gradle Plugin 4.1.2, compile/target SDK 30 and Java 8 source/target); compatibility with current Android Studio/Gradle/SDK versions was not tested.
- IMU streaming and firmware updates depend on hardware state, battery/storage status and supported device firmware; command APIs can report device-side failures.
- No Android build, emulator/device pairing, BLE interaction, firmware update, haptic/LED output or sensor capture was run.

## Evidence and provenance

- Upstream README: https://github.com/google/JacquardSDKAndroid/blob/main/README.md
- README blob SHA recorded in catalogue evidence: `248a8d3d3e5f729ed5aa0f38de7d21e85d442bad`
- Primary build/package documentation: sdk/build.gradle, sdk/sdk/build.gradle, sample/build.gradle, sample/app/build.gradle
- Selected implementation/documentation files inspected: sdk/sdk/src/main/java/com/google/android/jacquard/sdk/JacquardManager.java, sdk/sdk/src/main/java/com/google/android/jacquard/sdk/JacquardManagerImpl.java, sdk/sdk/src/main/java/com/google/android/jacquard/sdk/BleQueue.java, sdk/sdk/src/main/java/com/google/android/jacquard/sdk/dfu/DfuManager.java, sdk/sdk/src/main/java/com/google/android/jacquard/sdk/dfu/DfuManagerImpl.java, sdk/sdk/src/main/java/com/google/android/jacquard/sdk/command/PlayLedPatternCommand.java, sdk/sdk/src/main/java/com/google/android/jacquard/sdk/command/StartImuStreamingCommand.java, sample/app/src/main/java/com/google/android/jacquard/sample/scan/ScanViewModel.kt, sample/app/src/main/java/com/google/android/jacquard/sample/gesture/GestureViewModel.kt, sample/app/src/main/java/com/google/android/jacquard/sample/haptics/HapticsViewModel.kt
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual documentation/manifest/selected-source review, not an exhaustive source-code, build, test, runtime, security, deployment or performance audit.
