# microsoft/BuildCast

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/BuildCast
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:27:02+00:00

## Project purpose

--- topic: sample languages: products: ---

## Why this project is used

Example UWP Media Application to show best practices

## Core features

- Fluent design system (Acrylic material, Reveal highlight, Connected animations, ParallaxView, an Adobe XD UX Prototype etc): Fluent design system (Acrylic material, Reveal highlight, Connected animations, ParallaxView, an Adobe XD UX Prototype etc)
  - Evidence: README.md#Features
- XAML controls and features (NavigationView, swipe commanding, context menu with icons and SVG assets, LoadedImageService, conditional XAML etc): XAML controls and features (NavigationView, swipe commanding, context menu with icons and SVG assets, LoadedImageService, conditional XAML etc)
  - Evidence: README.md#Features
- Media playback including picture-in-picture and fullscreen views: Media playback including picture-in-picture and fullscreen views
  - Evidence: README.md#Features
- Inking and smart ink: Inking and smart ink
  - Evidence: README.md#Features
- Project Rome and AppServices: Project Rome and AppServices
  - Evidence: README.md#Features
- Background download service, Entity Framework and SQLite: Background download service, Entity Framework and SQLite
  - Evidence: README.md#Features
- Windows composition APIs (InteractionTracker, implicit animations, scene lighting): Windows composition APIs (InteractionTracker, implicit animations, scene lighting)
  - Evidence: README.md#Features
- Notifications with progress bar: Notifications with progress bar
  - Evidence: README.md#Features
- Share contract: Share contract
  - Evidence: README.md#Features

## Technology stack

- Languages: C#
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/BuildCast/App.xaml.cs, src/BuildCast/Controls/CustomMediaPlayer.xaml.cs, src/BuildCast/Controls/CustomMTC.xaml.cs, src/BuildCast/Controls/RemoteControl.xaml.cs

## Setup and usage

No setup information established.

## Limitations and caveats

- Known Issues: - Download progress reported via toasts / action center will not update when the app quits, even though the download will proceed using background transfer service. This is due to a known platform gap
- Known Issues: - Deploying / running BuildCast on a XBOX will result in the app crashing due to a platform bug that is being investigated. More details here.
- Known Issues: - A number of warnings have not been addressed
- Known Issues: - Things that didn't make it from the Build talk:
- Known Issues: - TreeView control: did not ship in the final Fall Creator's update
- Known Issues: - 360 video playback: this will come in a future update to the app

## Evidence and provenance

- README: https://github.com/microsoft/BuildCast/blob/master/README.md
- README SHA: ab0119422d33e61ec86b1abc89fe4b0bd748f26c
- Manifests: none
- Sampled source files: src/BuildCast/App.xaml.cs, src/BuildCast/Controls/CustomMediaPlayer.xaml.cs, src/BuildCast/Controls/CustomMTC.xaml.cs, src/BuildCast/Controls/RemoteControl.xaml.cs
- Git tree state: captured
- Evidence fingerprint: 5536e0439aec178e7e56870ab9fd5b45d78bc50fb627f84def7d3ade80a3ad12

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
