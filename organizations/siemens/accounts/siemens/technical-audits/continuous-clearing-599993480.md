# siemens/continuous-clearing

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/continuous-clearing
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T19:03:02+00:00

## Project purpose

The Continuous Clearing Tool scans and collects the 3rd party OSS components used in a NPM/NuGet/Maven/Python/Debian and uploads it to SW360 and Fossology by accepting respective project ID for license clearing.

## Why this project is used

The Continuous Clearing Tool scans and collects third-party open-source components used in projects based on NPM, NuGet, Debian, Maven, Python, Conan, Alpine, and Cargo. It then uploads the collected data to SW360 and FOSSology for license clearing, using the respective project ID provided.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, PowerShell, Dockerfile, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @angular-devkit/build-angular, @angular/animations, @angular/cli, @angular/common, @angular/compiler, @angular/compiler-cli, @angular/core, @angular/forms, @angular/language-service, @angular/platform-browser, @angular/platform-browser-dynamic, @angular/router, @types/jasmine, @types/jasminewd2, @types/node, charts, codelyzer, cyclonedx-maven-plugin, gettext, gs-maven, jasmine-core, jasmine-spec-reporter, joda-time, junit, karma, karma-chrome-launcher, karma-coverage-istanbul-reporter, karma-jasmine, karma-jasmine-html-reporter, maven-shade-plugin, pendulum, protractor, requirejs, rxjs, ts-node, tslib, tslint, typescript, zone.js
- Build/package tools: Docker build configuration, npm-compatible manifest, Maven project manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/SIT.APICommunications.UTest/AttachmentHelperUTest.cs, src/SIT.APICommunications.UTest/DebianJfrogAPICommunicationUTest.cs, src/SIT.APICommunications.UTest/FileInfoExtensionsUTest.cs, src/SIT.APICommunications.UTest/JfrogApicommunicationUTest.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/siemens/continuous-clearing/blob/main/README.md
- README SHA: fb26f1ac80943d5dc0d437244bd4120889317ec5
- Manifests: Dockerfile, DemoProject/NPMProject/package.json, src/SIT.Scan.UTest/SITScanUTTestFiles/POM.xml, src/SIT.Scan.UTest/SITScanUTTestFiles/PythonTestProject/pyproject.toml, src/SIT.Scan.UTest/SITScanUTTestFiles/TestDir/package.json, TestFiles/IntegrationTestFiles/SystemTest1stIterationData/Maven/POM.xml
- Sampled source files: src/SIT.APICommunications.UTest/AttachmentHelperUTest.cs, src/SIT.APICommunications.UTest/DebianJfrogAPICommunicationUTest.cs, src/SIT.APICommunications.UTest/FileInfoExtensionsUTest.cs, src/SIT.APICommunications.UTest/JfrogApicommunicationUTest.cs
- Git tree state: captured
- Evidence fingerprint: 547d7cb1f87cca83e3cc008b64588d252c73d263302867c4613d9e3f68b590ef

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
