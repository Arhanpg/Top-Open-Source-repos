# aws/amazon-chime-sdk-android

- Company: Amazon
- GitHub account: [aws](https://github.com/aws)
- Repository: https://github.com/aws/amazon-chime-sdk-android
- Default branch inspected: master
- Repository ID: 249543698
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/package metadata and selected implementation files inspected; no build, tests, hardware/device session, API call, cluster deployment or runtime validation executed.
- Confidence: high for documented project purpose/features; medium for compatibility and dependency interpretation.

## Project purpose

Amazon Chime SDK for Android is a Kotlin/Android client library for building real-time audio/video meeting and collaboration experiences that connect to meeting sessions created in an AWS account.

## Why this project is used

Android applications use it to join and control Chime meetings, manage local and remote media devices, publish or receive audio/video, share screen content and exchange in-meeting data messages without implementing the WebRTC/media session stack themselves.

## Core features

- **Meeting session lifecycle:** Creates a MeetingSession from meeting and attendee credentials, starts/stops audio-video clients and reports session/connection status.
- **Audio device and mute controls:** Supports audio-device selection, mute/unmute, audio mode/configuration, active-speaker and audio observer callbacks.
- **Local and remote video:** Controls local camera publishing and remote video subscriptions/tiles, supports custom video sources and video configuration/resolution options.
- **Screen/content sharing:** ContentShareController starts and stops a content-sharing video source and provides observers for share lifecycle state.
- **Meeting metrics:** MetricsObserver receives observable audio, video and content-share quality metrics from the meeting session.
- **Realtime data messaging:** Provides topic-based send/receive APIs for small meeting data messages; the README documents a 2 KB payload limit and optional message lifetime.
- **Voice Focus and background filters:** Optional modules support Amazon Voice Focus background noise reduction and background blur/replacement with an image.
- **Redundant audio recovery:** The SDK can send redundant audio packets when packet loss is detected, with an AudioVideoConfiguration option to disable the behaviour.
- **ARM and media-module variants:** The package separates the main SDK from media variants and an optional ML module, including audio-only and x86-stub artifact variants for universal packaging.

## Technology stack

- Languages: Kotlin, Java, Gradle
- Frameworks/libraries: Android SDK; Amazon Chime meeting/media APIs; Kotlin Coroutines; AndroidX
- Dependencies: amazon-chime-sdk-media AAR, amazon-chime-sdk-machine-learning AAR (optional), Kotlin stdlib 1.9.10, kotlinx-coroutines-core/android 1.3.3, AndroidX Core KTX 1.2.0, AndroidX Lifecycle Runtime KTX 2.9.2, Gson 2.9.0
- Build/package tools: Gradle; Android Gradle Plugin 8.6.1; Kotlin Gradle Plugin 1.9.10; Dokka; Detekt; ktlint; JaCoCo
- Runtimes: Java 17 compile target; Kotlin JVM target 17; Android min SDK 21; compile/target SDK 35 in root build configuration
- Databases/storage: Not established / not applicable
- Infrastructure: AWS Chime meeting-session resources created in the user's AWS account; AWS Chime media service endpoints
- Platforms: Android ARM devices for media-enabled operation; x86/x86_64 artifacts are stub variants for universal APK packaging and do not provide audio/video media operation

## Setup and usage

- Add the main `software.aws.chimesdk:amazon-chime-sdk` artifact from Maven Central and choose the matching media artifact; the full-featured ARM media and ML artifacts are included by default in the published aggregate, while audio-only/x86-stub variants require explicit dependency exclusions/replacement.
- Create meeting and attendee resources through an AWS server-side application, then pass the corresponding meeting/attendee configuration into the Android MeetingSession.
- Use AudioVideoFacade for meeting start/stop, audio/video devices, local/remote video, metrics and data messages; use ContentShareController for content sharing.
- For background blur/replacement, include the optional machine-learning module. Voice Focus and redundant audio are separately configurable capabilities.
- The root Gradle file currently sets Java 17, Kotlin 1.9.10, Android Gradle Plugin 8.6.1 and min SDK 21; the README warns that x86-stub artifacts cannot run audio/video on x86 devices/emulators.
- README, root/module Gradle files, DefaultAudioVideoController.kt and DefaultContentShareController.kt were inspected; no Android build, AWS meeting creation, meeting join, media session, device test or network call was run.

## Limitations and caveats

- The SDK connects to meeting-session resources that must already be created in an AWS account; it is a client media SDK, not the meeting backend or account provisioning service.
- The media SDK variants are architecture-sensitive: the README explicitly says x86/x86_64 stub artifacts are for universal packaging and cannot provide audio/video operation on x86 hardware/emulators.
- Voice Focus/background filters require the optional ML SDK; selecting mismatched media/ML release versions or mixing binaries from releases is discouraged by the README.
- Audio redundancy can increase bandwidth consumption substantially (the README notes up to three times normal audio bandwidth during detected packet loss).
- Meeting data messages have a documented 2 KB size limit; topic and lifetime rules apply.
- No build, backend deployment, meeting join, audio/video/screen-share session or real-device media test was performed.

## Evidence and provenance

- Upstream README: https://github.com/aws/amazon-chime-sdk-android/blob/master/README.md
- README blob SHA recorded in catalogue evidence: `3f2c9ff1037b0be6581c2924b2f150a1b6df0856`
- Manifests/build metadata inspected: build.gradle, amazon-chime-sdk/build.gradle, app/build.gradle
- Selected implementation files inspected: amazon-chime-sdk/src/main/java/com/amazonaws/services/chime/sdk/meetings/audiovideo/DefaultAudioVideoController.kt, amazon-chime-sdk/src/main/java/com/amazonaws/services/chime/sdk/meetings/audiovideo/contentshare/DefaultContentShareController.kt, amazon-chime-sdk/src/main/java/com/amazonaws/services/chime/sdk/meetings/session/DefaultMeetingSession.kt, amazon-chime-sdk/build.gradle, build.gradle
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual README/manifest/selected-source review, not an exhaustive source-code, build, test, integration, security, deployment or performance audit.
