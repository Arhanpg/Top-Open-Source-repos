# aws/amazon-chime-sdk-js

- Catalogue company: Amazon
- GitHub account: [aws](https://github.com/aws)
- Repository: https://github.com/aws/amazon-chime-sdk-js
- Default branch inspected: main
- Repository ID: 216939647
- License / content licence: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary manifests and selected implementation/documentation files inspected; no builds, tests, application runs, cloud calls, cluster deployments or host changes executed.
- Confidence: high for documented purpose/features; medium for compatibility and stack interpretation.

## Project purpose

Amazon Chime SDK for JavaScript is a TypeScript/JavaScript client library for building web applications with real-time audio/video meetings, screen/content sharing and Amazon Chime SDK messaging. It connects browser clients to meeting and messaging resources provisioned in the developer's AWS account.

## Why this project is used

Web application teams use it to integrate interactive meetings and communication features using the browser's media devices and WebRTC stack, while the SDK handles meeting-session signaling, media controls, reconnection, event reporting, device selection and content-share workflows.

## Core features

- **Meeting session and signaling:** DefaultMeetingSession coordinates meeting configuration, the WebSocket-based signaling adapter, audio/video facade, event controller, reconnection controller and media-stream broker.
- **Audio/video device management:** DeviceController enumerates and selects microphones, cameras and speakers, handles browser media permissions/device changes, and manages audio/video stream acquisition and mute state.
- **Local and remote video tiles:** The SDK manages video tile bindings, local video publishing and remote attendee video subscriptions; it exposes video quality and downlink/uplink bandwidth policy controls.
- **Screen/content sharing:** ContentShareController starts/stops content-share streams, receives shared-content tiles and supports simulcast/SVC configuration for supported browser implementations.
- **In-meeting data messages:** Meeting sessions support topic-based data messages with sender/attendee metadata and message lifetime controls.
- **Meeting and messaging client APIs:** The README documents both meeting-session setup and a distinct messaging-session setup for Amazon Chime SDK messaging capabilities.
- **Media processing and filters:** Video processor interfaces allow frame-by-frame outgoing video processing and background filtering; the guide also covers Amazon Voice Focus and echo reduction integration.
- **Quality, recovery and observability:** The SDK exposes meeting events, connection/quality metrics, reconnect behaviour, meeting-readiness checks and troubleshooting hooks.
- **Browser compatibility and examples:** The repository includes browser demos, integration tests and developer guides for PSTN audio examples, meeting events, simulcast, bandwidth policies, content share and messaging.

## Technology stack

- Languages: TypeScript, JavaScript, HTML/CSS for demos
- Frameworks/libraries: Browser WebRTC APIs; Web Audio API; Amazon Chime SDK meeting/messaging APIs; AWS SDK for JavaScript v3
- Dependencies: @aws-sdk/client-chime-sdk-messaging 3.x, @aws-crypto/sha256-js, protobufjs, pako, ua-parser-js, detect-browser, resize-observer
- Build/package tools: Node.js >=20; npm >=10; TypeScript 5.8; ESLint; Mocha; nyc; Typedoc; Ruby helper scripts for release/docs packaging
- Runtimes: Supported desktop/mobile browsers with WebRTC and media-device APIs; Node.js >=20 for build/test/tooling
- Databases/storage: Not established / not applicable
- Infrastructure: Amazon Chime SDK meeting resources and messaging channels created through AWS APIs; AWS signaling/media services; Optional Amazon Voice Focus/Media Transform resources
- Platforms: Browser-based web applications; exact browser support depends on the published browser support matrix

## Setup and usage

- Install from npm with `npm install amazon-chime-sdk-js` (the inspected package is version 3.34.0 and declares Node.js >=20/npm >=10 for development tooling).
- Create meeting and attendee resources through a backend using AWS control-plane credentials; pass the meeting/attendee information to MeetingSessionConfiguration in the browser client.
- Instantiate DefaultMeetingSession, select media devices through DeviceController, register AudioVideoObserver callbacks and call the audioVideo facade to start/stop the meeting.
- Use ContentShareController for screen sharing, and use the SDK's separate messaging client/session setup for channel messaging.
- For production, follow the README's browser compatibility, Content Security Policy, security and bandwidth guides; keep AWS credentials and meeting creation logic on the server side.
- README, package.json, MeetingSession/DefaultMeetingSession, DefaultDeviceController and DefaultContentShareController sources were inspected; no npm install, TypeScript build, browser meeting or AWS API call was performed.

## Limitations and caveats

- The JavaScript SDK is a client library; meeting and attendee creation, identity authorization and credential issuance must be handled by a secure backend using AWS control-plane APIs.
- Browser support and media capabilities vary by browser/device and can be limited by permissions, codecs, network, enterprise firewalls and WebRTC implementation differences.
- Media processing/Voice Focus features may require compatible browser, WASM/WebAssembly or media-transform resources and may add CPU/network overhead.
- Meeting, messaging, recording/media pipeline and PSTN services may incur AWS charges and require separate service configuration; the SDK alone does not provision them.
- No browser support test, audio/video session, screen-share, network-loss/reconnect test, messaging exchange or performance measurement was run.

## Evidence and provenance

- Upstream README: https://github.com/aws/amazon-chime-sdk-js/blob/main/README.md
- README blob SHA recorded in catalogue evidence: `694057b60e609db1a8803c691bd1d512f1035b11`
- Build/package metadata inspected: package.json, integration/package.json, demos/browser/package.json
- Selected source/documentation files inspected: src/meetingsession/DefaultMeetingSession.ts, src/devicecontroller/DefaultDeviceController.ts, src/contentsharecontroller/DefaultContentShareController.ts, src/audiovideofacade/DefaultAudioVideoFacade.ts, package.json
- Company/account mapping: verified in `config/company_accounts.csv`; special licensing and authorship caveats are described above.
- This is a manual README/manifest/selected-source review, not an exhaustive source-code, build, test, security, deployment or performance audit.
