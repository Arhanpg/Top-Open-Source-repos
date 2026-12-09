# aws-samples/sample-kvs-relay

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-kvs-relay](https://github.com/aws-samples/sample-kvs-relay)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-kvs-relay/blob/main/README.md)
- README blob SHA: d70d99497be416997e27a1329f0bc2f06b0660ce
- README bytes captured: 8419
- README truncated at capture limit: False
- Repository ID: 1251885632
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:33:15+00:00

### Short excerpt (up to 300 words)

> flowchart LR Camera["Client (ffmpeg)"] Tested on Ubuntu 24.04 **AWS Credentials**: This sample

### README headings

- kvs-relay
- Deployment Patterns
- Edge Gateway Pattern
- Cloud Gateway Pattern
- Prerequisites
- Build
- 1. Clone
- 2. Build KVS WebRTC C SDK
- 3. Build KVS Producer C SDK
- 4. Build kvs-relay
- Usage
- Set AWS credentials
- Optional: enable SRT AES encryption (10-79 characters)
- Recommended when running over the internet or untrusted networks
- SRT input (default: bind to all interfaces, port 4900)
- RTP input
- Bind to a specific interface (recommended for edge deployments
- with multiple NICs, e.g. allow only the camera-side LAN)
- WebRTC + KVS Video Streams recording
- Sending Test Video
- SRT (client to server)
- On client (requires: ffmpeg, srt-live-transmit)
- -f avfoundation is macOS-specific; replace with the appropriate capture source for your platform
- RTP (client to server)
- On client (no srt-live-transmit needed, ffmpeg sends directly)
- -f avfoundation is macOS-specific; replace with the appropriate capture source for your platform
- Local loopback (with timestamps)
- Notes
- Security Considerations
- Internal Architecture

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Internal Architecture

> flowchart LR Camera["Client (ffmpeg)"]

### Technology and requirements: Prerequisites

> Tested on Ubuntu 24.04

### Limitations and security: Security Considerations

> **AWS Credentials**: This sample

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C | 53,733 |
| Shell | 1,705 |
| Makefile | 1,161 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-06-18T19:02:13Z
- Last pushed: 2026-05-28T02:17:36Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-kvs-relay)
- [README](https://github.com/aws-samples/sample-kvs-relay/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-kvs-relay/issues)
- [Releases](https://github.com/aws-samples/sample-kvs-relay/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
