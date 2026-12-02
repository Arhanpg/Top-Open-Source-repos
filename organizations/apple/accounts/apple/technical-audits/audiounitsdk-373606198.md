# apple/AudioUnitSDK

- Company: Apple
- GitHub account: [apple](https://github.com/apple)
- Repository: https://github.com/apple/AudioUnitSDK
- Default branch inspected: main
- Repository ID: 373606198
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary package/build metadata and selected implementation files inspected; no build, tests, device/host integration, cloud API call, deployment or runtime validation executed.
- Confidence: high for README/source-described features and identified implementation gaps; medium for compatibility interpretation.

## Project purpose

Apple AudioUnitSDK is a set of C++ base classes and utility sources that wrap/extend the Core Audio Audio Unit C APIs. It provides scaffolding for building custom audio effects, instruments, generators and MIDI-capable Audio Units on Apple platforms.

## Why this project is used

Audio plug-in developers use it to implement Audio Units through a C++ class model instead of wiring every Audio Unit component entry point, property, parameter, render callback and host interaction directly against the lower-level C API.

## Core features

- **Common Audio Unit component base:** AUBase implements common Audio Unit component lifecycle, property, parameter, bus/element, stream-format and render-related scaffolding for derived Audio Units.
- **Effect plug-in base:** AUEffectBase provides a base class for audio effects, including input/output bus handling, channel-configuration validation, bypass/in-place processing properties and per-channel kernel management.
- **Music device/instrument base:** MusicDeviceBase provides an instrument-oriented base class for Audio Units that receive musical events and generate audio.
- **MIDI-capable base classes:** AUMIDIBase and related MIDI effect/device classes provide MIDI event and MIDI stream handling for supported Audio Unit component types.
- **Component factory registration:** The sample demonstrates deriving from AUBase, AUEffectBase or MusicDeviceBase and registering component entry points through `AUSDK_COMPONENT_ENTRY`.
- **Utility classes and Core Audio wrappers:** The SDK includes utility headers and helpers that wrap Audio Unit/Core Audio APIs, including parameter, property, buffer, event and component support.
- **Real-time-safety annotations:** Version 1.4.0 adopts nonblocking/real-time-safety annotation macros and improves exception safety in render paths and buffer allocation.
- **Xcode static-library or source integration:** The README documents building `libAudioUnitSDK.a` from the Xcode project or adding the SDK source directly to an application/plugin target.

## Technology stack

- Languages: C++23 in current v1.4.0, Objective-C/C APIs consumed through Apple Core Audio headers, Objective-C++/C++ in sample and implementation files
- Frameworks/libraries: Apple Audio Unit API; Core Audio; AudioToolbox; AUBase/AUEffectBase/MusicDeviceBase/AUMIDIBase
- Dependencies: Xcode and Apple platform SDKs, AudioUnit/CoreAudio framework headers and libraries
- Build/package tools: Xcode project `AudioUnitSDK.xcodeproj`; Apple Clang toolchain; Static library target `libAudioUnitSDK.a`
- Runtimes: C++23 for v1.4.0 (uses `std::expected`); Audio Unit host/runtime provided by macOS/iOS
- Databases/storage: Not established / not applicable
- Infrastructure: 
- Platforms: macOS 11.0 or later; iOS 14.0 or later

## Setup and usage

- Install Xcode and open `AudioUnitSDK.xcodeproj`; build the AudioUnitSDK target to produce `libAudioUnitSDK.a`, or add the SDK source directly to the consuming target.
- Add the SDK's `include` directory to Header Search Paths and link the static library or compile the source files into the Audio Unit project.
- Derive a plug-in implementation from the appropriate base class: AUBase for a custom component, AUEffectBase for an effect, MusicDeviceBase for an instrument/generator, or an appropriate MIDI base for MIDI-aware components.
- Implement the required processing/event behaviour and register component entry points using the `AUSDK_COMPONENT_ENTRY` macro, following the EmptyPlugIns sample.
- The current README lists macOS 11/iOS 14 minimum deployment targets. Version 1.4.0 requires C++23; older SDK changelog entries used C++20/C++23 transitions, so pin the matching toolchain for the SDK revision.
- README, Xcode project, AUBase.h, AUEffectBase.h, AUMIDIBase.h, AUBase/AUEffectBase implementation files and EmptyPlugIns.cpp sample were inspected; no Xcode build, Audio Unit host load or real-time render test was run.

## Limitations and caveats

- This is plug-in scaffolding and utility code, not a complete audio effect, instrument, DAW, audio engine or host application; the consuming developer must implement the actual DSP/event behaviour.
- Audio Unit APIs, component types, entitlement/hosting constraints and available features differ across macOS and iOS; the README supports macOS 11/iOS 14 or later, but not every Audio Unit type is available on every target.
- The current v1.4.0 changelog requires C++23 for `std::expected`; older project configurations using C++17/C++20 will not necessarily build the current sources unchanged.
- Audio render paths have real-time constraints; allocations, blocking locks, I/O and unsafe exception behaviour in custom processing code can cause glitches or host instability even when the base SDK is used.
- No Xcode build, plug-in signing, host registration, Audio Unit validation, DSP execution or real-time performance test was performed.

## Evidence and provenance

- Upstream README: https://github.com/apple/AudioUnitSDK/blob/main/readme.md
- README blob SHA recorded in catalogue evidence: `a984fbe0cbc0ef91fd53ae8a78adcecdde554b7b`
- Primary manifest/build resources inspected: AudioUnitSDK.xcodeproj/project.pbxproj, include/AudioUnitSDK/AUBase.h, include/AudioUnitSDK/AUEffectBase.h, include/AudioUnitSDK/AUMIDIBase.h
- Selected implementation files inspected: README.md, AudioUnitSDK.xcodeproj/project.pbxproj, include/AudioUnitSDK/AUBase.h, include/AudioUnitSDK/AUEffectBase.h, include/AudioUnitSDK/AUMIDIBase.h, src/AudioUnitSDK/AUEffectBase.cpp, src/AudioUnitSDK/AUMIDIBase.cpp, demos/EmptyPlugIns/EmptyPlugIns.cpp
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual README/manifest/selected-source review, not an exhaustive source-code, build, test, security, deployment or performance audit.
