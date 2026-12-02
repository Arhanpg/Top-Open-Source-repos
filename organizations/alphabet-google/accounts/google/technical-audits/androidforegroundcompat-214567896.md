# google/AndroidForegroundCompat

- Company: Alphabet (Google repository account)
- GitHub account: [google](https://github.com/google)
- Repository: https://github.com/google/AndroidForegroundCompat
- Default branch inspected: master
- Repository ID: 214567896
- Licence: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/dependency metadata and selected implementation files inspected; no build, test, runtime, API call, deployment, inference or benchmark execution.
- Confidence: high for README/source-described features; medium for dependency and platform interpretation.

## Project purpose

AndroidForegroundCompat is a small Java Android library that backports View foreground drawable support to Android 5.0+ (API 21+), extending foreground behaviour beyond FrameLayout on older Android releases.

## Why this project is used

Android developers use it when a View hierarchy needs foreground drawables, tinting and gravity without adding wrapper layouts or requiring Android 6.0/API 23 native foreground support on every View.

## Core features

- **Foreground drawable backport:** Provides foreground drawable get/set operations on supported View classes on Android versions before API 23; API 23+ uses native View foreground behaviour where available.
- **Foreground properties:** Exposes get/set methods for foreground gravity, tint list and tint mode, with a shared compatibility facade.
- **AppCompat widget support:** Provides compatible subclasses such as ForegroundAutoCompleteTextView that delegate foreground drawing and drawable state handling to ForegroundHelper.
- **Existing FrameLayout/native behaviour:** The ForegroundCompat facade uses FrameLayout's existing foreground implementation, native View methods on supported newer targets, or the library's ForegroundCompatView interface.
- **Published Android library:** The README documents Gradle integration through `me.zhanghai.android.foregroundcompat:library:1.0.2`.
- **AndroidX compatibility:** The Android library module depends on AndroidX AppCompat and compiles with Java 8 source/target compatibility.

## Technology stack

- Languages: Java, Gradle build scripts
- Frameworks/libraries: Android SDK; AndroidX AppCompat; Android View/Drawable APIs
- Dependencies: androidx.appcompat:appcompat 1.4.1, Android Gradle Plugin 7.1.3, Vanniktech Maven Publish Gradle plugin 0.15.1
- Build/package tools: Gradle; Android Gradle Plugin; Maven Publish plugin
- Runtimes: Android API 21+ (minSdkVersion 21); Java 8 source/target compatibility
- Databases/storage: Not established / not applicable
- Infrastructure: Not established
- Platforms: Android; compile SDK 31 and target SDK 31 in the inspected module build

## Setup and usage

- Add `implementation 'me.zhanghai.android.foregroundcompat:library:1.0.2'` to the Android app module.
- Use one of the provided supported View subclasses, or use `ForegroundCompat` for compatible get/set foreground, gravity and tint operations on supported view types.
- The library module sets minSdkVersion 21, compileSdkVersion 31 and targetSdkVersion 31; these are the values in the inspected build file, not a claim about current recommended Android SDK levels.
- The upstream README explicitly states that this is not an officially supported Google product. The code carries Google LLC copyright, but the repository should not be represented as a Google-supported Android platform component.
- README, root/library Gradle files, ForegroundCompat.java and ForegroundAutoCompleteTextView.java were inspected; no Gradle build or Android instrumentation test was run.

## Limitations and caveats

- The README explicitly says this is not an officially supported Google product; Google account ownership and copyright do not imply an official supported product commitment.
- The module's checked-in compile/target SDK values (31) and AGP 7.1.3 are historical; compatibility with current Android Gradle Plugin and SDK versions was not tested.
- Only the library's supported View classes or views implementing ForegroundCompatView gain the pre-API-23 compatibility implementation; arbitrary Views that do not implement the interface cannot be assumed to support the backport.
- No Android application was built, installed or exercised on an emulator/device.

## Evidence and provenance

- Upstream README: https://github.com/google/AndroidForegroundCompat/blob/master/README.md
- README blob SHA recorded in catalogue evidence: `1a6a819dc4b9253e62592209659550bea6788cae`
- Build/dependency manifests inspected: build.gradle, library/build.gradle
- Selected implementation files inspected: library/src/main/java/me/zhanghai/android/foregroundcompat/ForegroundCompat.java, library/src/main/java/me/zhanghai/android/foregroundcompat/ForegroundAutoCompleteTextView.java, library/build.gradle
- Company/account mapping: verified in `config/company_accounts.csv`; project-specific attribution and licensing caveats are recorded above.
- This is a manual README/manifest/selected-source review, not an exhaustive code, build, test, security, deployment or performance audit.
