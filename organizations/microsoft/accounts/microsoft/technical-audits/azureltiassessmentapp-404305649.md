# microsoft/AzureLTIAssessmentApp

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AzureLTIAssessmentApp
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:30:09+00:00

## Project purpose

Most modern Learning Management systems (LMS), such as Moodle, Blackboard and Canvas, support extensions using LTI protocol - an education technology, which represents a method for a learning system to connect with external applications.

## Why this project is used

Most modern Learning Management systems (LMS), such as Moodle using LTI protocol - an education technology, which represents a method for a learning system to connect with external applications.  Assessment App is an LTI extension, implemented as a web application, which can be integrated into LMS using LTI protocol to allow Educators to easily create and manage assessments.  The Assessment App aims to reduce time spent by Educators on assessment management because it works independently from any LMS, provides a unified user interface and eliminates the need to transfer the questions from one format to another when switching between different LMS.

## Core features

- **Single Sign-On (SSO)** - to access the Assessment App, users only need to sign into their institution’s LMS.: **Single Sign-On (SSO)** - to access the Assessment App, users only need to sign into their institution’s LMS.
  - Evidence: README.md#Key Features:
- **Participants and Grading** - the Assessment App securely retrieves the course participants from LMS and returns their grades back to LMS grade book.: **Participants and Grading** - the Assessment App securely retrieves the course participants from LMS and returns their grades back to LMS grade book.
  - Evidence: README.md#Key Features:
- **Assessment Analytics** - illustrative insights for educators.: **Assessment Analytics** - illustrative insights for educators.
  - Evidence: README.md#Key Features:

## Technology stack

- Languages: TypeScript, C#, PowerShell, HTML, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @azure/msal-browser, @azure/msal-react, @azure/static-web-apps-cli, @fluentui/example-data, @fluentui/react, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/d3, @types/file-saver, @types/html-to-text, @types/jest, @types/node, @types/react, @types/react-dom, @types/react-helmet, @types/react-router-dom, @types/selenium-webdriver, axios, azure-functions-core-tools, concurrently, d3, fast-xml-parser, file-saver, gift-pegjs, html-react-parser, nth-check, react, react-countdown-circle-timer, react-dev-utils, react-dom, react-grid-system, react-helmet, react-router-dom, react-scripts, resolve-url-loader, selenium-webdriver, typescript, web-vitals
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: client/src/utils/FluentUI/index.ts, client/src/App.tsx, client/src/components/AssessmentCommandBar.tsx, client/src/components/AssessmentStatisticsComponent.tsx

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AzureLTIAssessmentApp/blob/main/README.md
- README SHA: 6f28a8b7090bce960825011229e4a5a58fe495df
- Manifests: client/package.json
- Sampled source files: client/src/utils/FluentUI/index.ts, client/src/App.tsx, client/src/components/AssessmentCommandBar.tsx, client/src/components/AssessmentStatisticsComponent.tsx
- Git tree state: captured
- Evidence fingerprint: ce9fb8057a83f9e3cae237bd3b310163b31efaefadbb6b0a6d3d69c0f955b7b6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
