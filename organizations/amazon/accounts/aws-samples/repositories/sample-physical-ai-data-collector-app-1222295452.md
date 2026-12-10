# aws-samples/sample-physical-ai-data-collector-app

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-physical-ai-data-collector-app](https://github.com/aws-samples/sample-physical-ai-data-collector-app)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-physical-ai-data-collector-app/blob/main/README.md)
- README blob SHA: ec837c01f574c9a19910bba5b551575c5c4ae55d
- README bytes captured: 17814
- README truncated at capture limit: False
- Repository ID: 1222295452
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:13:02+00:00

### Short excerpt (up to 300 words)

> adb install -r app/build/outputs/apk/debug/app-debug.apk flowchart TD subgraph Devices["📱

### README headings

- Android PAI Data Ingestion App
- System Architecture
- Auth Flow
- Stacks Overview
- Directory Structure
- Quick Start
- 1. Deploy AWS Backend
- First time only
- Deploy all stacks (dev mode = default)
- Or deploy individually
- 2. Configure Android App
- 3. Build Android APK
- APK: app/build/outputs/apk/debug/app-debug.apk
- Install on connected device
- 4. Create QR Invite and Register
- Email Verification
- Dev Mode (Default)
- Deploy in dev mode (default — no change needed)
- or explicitly:
- Prod Mode
- Data Viewer
- Login
- Features
- Capture List
- Video Viewer (작업 3)
- Sensor Data Viewer (작업 4)
- Label Editor
- Redeploy Viewer
- Admin Console
- Login

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install on connected device

> adb install -r app/build/outputs/apk/debug/app-debug.apk

### Architecture and design: System Architecture

> flowchart TD subgraph Devices["📱

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 158,566 |
| Kotlin | 110,985 |
| Python | 65,055 |
| JavaScript | 9,743 |
| CSS | 3,628 |
| Shell | 2,064 |
| HTML | 932 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- build.gradle.kts (capture: captured)
- app/build.gradle.kts (capture: captured)
- infra/package.json (capture: captured) — dependency clues: aws-cdk, aws-cdk-lib, constructs, ts-node, typescript
- infra/admin/package.json (capture: captured) — dependency clues: @types/qrcode, @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, postcss, qrcode, react, react-dom, tailwindcss, typescript, vite
- infra/viewer/package.json (capture: captured) — dependency clues: @types/hammerjs, @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, chart.js, chartjs-plugin-annotation, chartjs-plugin-zoom, hammerjs, postcss, react, react-dom, tailwindcss, typescript, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-05-10T16:51:42Z
- Last pushed: 2026-05-10T16:51:38Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-physical-ai-data-collector-app)
- [README](https://github.com/aws-samples/sample-physical-ai-data-collector-app/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-physical-ai-data-collector-app/issues)
- [Releases](https://github.com/aws-samples/sample-physical-ai-data-collector-app/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
