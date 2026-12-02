# google/ExoPlayer

- Catalogue company: Alphabet (Google)
- GitHub account: [google](https://github.com/google)
- Repository: https://github.com/google/ExoPlayer
- Default branch inspected: release-v2
- Repository ID: 20818126
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/package configuration and selected implementation/documentation files inspected; no build, tests, deployment, device integration or model runtime executed.
- Confidence: high for documented features/source changes; medium for stack/target compatibility.

## Project purpose

ExoPlayer is an extensible media-player library for Android applications. It provides a high-level Player API and modular media-source, renderer, track-selection, data-source and decoding components for local and streamed media playback.

## Why this project is used

Android media applications used ExoPlayer to add audio/video playback with playlist control, track selection, adaptive streaming, custom rendering and media-format extensions without implementing the playback engine from scratch.

## Core features

- **High-level playback API:** Player defines playback state, play/pause/seek, playlist and timeline management, available commands, playback parameters, current track information and listener callbacks.
- **Modular renderer architecture:** DefaultRenderersFactory assembles audio, video, text, metadata and camera-motion renderers, with extension renderers available through configurable priority modes.
- **Adaptive streaming sources:** The source tree contains dedicated HLS and DASH MediaSource implementations, including playlist/manifest tracking, media-period loading and error-handling policies.
- **Track selection and media metadata:** The Player API exposes track groups/selections, MediaMetadata, repeat/shuffle modes and ad-playback state.
- **Android video/audio output integration:** The Player API supports Android Surface, SurfaceHolder, SurfaceView and TextureView outputs, along with audio attributes and media-codec rendering.
- **Testing and modular publishing:** The Gradle build is divided into modules such as core, common, container, datasource, decoder, extractor and database, with Robolectric, MockWebServer and instrumentation test dependencies.

## Technology stack

- Languages: Java, Kotlin in selected Android project modules and examples, Gradle build scripts
- Frameworks/libraries: Android SDK MediaCodec APIs; AndroidX annotations/core; ExoPlayer Player/MediaSource/Renderer architecture; Guava
- Dependencies: AndroidX Annotation, AndroidX Core, Guava, OkHttp MockWebServer (tests), Robolectric (tests), JUnit/Mockito/Truth (tests)
- Build/package tools: Gradle multi-module Android build; Android Gradle Plugin configuration shared through common_library_config.gradle; Javadoc/publish Gradle scripts
- Runtimes: Android runtime; module-specific min SDK/API requirements must be checked in the relevant Gradle configuration
- Databases/storage: Not established / not applicable
- Infrastructure: HTTP/file/data-source media input; no server infrastructure is provided by the player library
- Platforms: Android applications

## Setup and usage

- The repository README explicitly marks this GitHub project deprecated and says users should migrate to AndroidX Media3; ExoPlayer 2.19.1 was the final artifact released from this repository.
- For maintenance or historical projects, inspect the module-specific Gradle configuration and include only the required ExoPlayer modules (for example `exoplayer-core`, HLS or DASH modules) rather than assuming all features are present in one artifact.
- Use the Player API to prepare media items, register Player.Listener callbacks and control playback on the application's player thread; select an appropriate MediaSource for the streaming format.
- For new Android development, follow the official AndroidX Media3 migration guide and use the maintained codebase at https://github.com/androidx/media.
- README, Player.java, DefaultRenderersFactory.java, HlsMediaSource.java, DashMediaSource.java and core/common Gradle module files were inspected; no Gradle build, Android playback session or media-stream test was run.

## Limitations and caveats

- Deprecated project: the README states commits stopped on 2024-04-03 for the dev-v2 branch, ExoPlayer 2.19.1 was the last release and no further releases are planned.
- AndroidX Media3 contains the maintained continuation of this code; new applications should use Media3 rather than start on this repository's old `com.google.android.exoplayer2` package.
- The inspected source itself marks HLS and default renderer classes deprecated and directs users to Media3.
- Supported formats, DRM, extensions and API availability depend on the modules and Android platform version included by the application.
- No build, emulator playback, DRM integration, HLS/DASH stream test, codec compatibility test or benchmark was performed.

## Evidence and provenance

- Upstream README: https://github.com/google/ExoPlayer/blob/release-v2/README.md
- README blob SHA recorded in catalogue evidence: `13ac27818f2bdb9ad25dbfa5cfce2334863797b6`
- Build/package metadata inspected: build.gradle, library/core/build.gradle, library/common/build.gradle
- Selected source/documentation files inspected: library/common/src/main/java/com/google/android/exoplayer2/Player.java, library/core/src/main/java/com/google/android/exoplayer2/DefaultRenderersFactory.java, library/hls/src/main/java/com/google/android/exoplayer2/source/hls/HlsMediaSource.java, library/dash/src/main/java/com/google/android/exoplayer2/source/dash/DashMediaSource.java, library/core/build.gradle, library/common/build.gradle
- Company/account mapping: verified in `config/company_accounts.csv`; repository-specific status, deprecation and branch caveats are stated above.
- This is a manual documentation/manifest/selected-source review, not an exhaustive source-code, build, test, security, deployment or performance audit.
