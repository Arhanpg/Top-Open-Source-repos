# microsoft/Broadcast-Development-Kit

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Broadcast-Development-Kit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T10:04:52+00:00

## Project purpose

This is a **PRE-RELEASE** project and is still in development. This project uses the application-hosted media bot SDKs and APIs, which are still in **BETA**.

## Why this project is used

Tools for Broadcasters utilizing Teams

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Application/Call/Commands/DeleteCallContext.cs, src/Application/Call/Commands/GenerateStreamKey.cs, src/Application/Call/Commands/RequestEndCall.cs, src/Application/Call/Commands/RequestInviteBot.cs

## Setup and usage

- Getting Started: This section will guide you through the process of configuring the solution to run it locally and/or in azure.

## Limitations and caveats

- Sharing a real-time conversation in a streaming platform: A simple use case is wanting to share a stream a conversation to a streaming service, where the "camera" automatically switches to the participant that is speaking. This can be achieved extracting the **primary speaker** from the meeting and sending it to the streaming service using SRT (or RTMPS).
- Limitations and known issues: There are some known issues in the current version of this solution:
- Limitations and known issues: - When injecting content into a meeting using an RTMPS source in pull mode (i.e. you give BDK an RTMPS URL to pull the content from it), if the source stops transmitting content while the injection is still active, then an exception is thrown in the GStreamer pipeline once the injection is stopped in the BDK. This exception causes the Bot Service r
- Limitations and known issues: This solution currently has some limitations:
- Limitations and known issues: - The audio of all teams participants is shared in a single audio feed. Although all media extractions form the meeting contain both audio and video, the audio of all streams will be the combined audio of the meeting. If you need to use several extractions in a video production solution, use the audio from one of the feeds and mute the rest.
- Limitations and known issues: - No composed view of the call (e.g. 4x4 or 9x9 participants) is available with this solution.
- Limitations and known issues: - The current implementation supports one meeting per VM, and only one VM. Therefore, it can be used only in one meeting at a time. The solution can be updated to support more VM instances running in parallel.
- Limitations and known issues: - While this solution can extract the screen share feed, it cannot extract content that is shared in the meeting. For example, if you share a Power Point presentation directly in the meeting, this solution can not capture and extract that content. That is because while the screen share is a media feed, the content shared directly in the meeting is 

## Evidence and provenance

- README: https://github.com/microsoft/Broadcast-Development-Kit/blob/main/README.md
- README SHA: 8b95e5a6f5a0148c8df432b0f285e04f29342470
- Manifests: none
- Sampled source files: src/Application/Call/Commands/DeleteCallContext.cs, src/Application/Call/Commands/GenerateStreamKey.cs, src/Application/Call/Commands/RequestEndCall.cs, src/Application/Call/Commands/RequestInviteBot.cs
- Git tree state: captured
- Evidence fingerprint: 1bc8e89caaa180a5f3c30725718a29707ce5f0b8f5bd4d75d86395183c4ecbb3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
