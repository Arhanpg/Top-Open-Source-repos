# dotnet/cli-migrate

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/cli-migrate
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T14:59:46+00:00

## Project purpose

This repository contains the code for the dotnet migrate command that was previously under dotnet/cli, and that migrates "project.json" based projects to "csproj" based projects. Please see the public documentation for more information.

## Why this project is used

This repository contains the code for the dotnet migrate command that was previously under dotnet/cli, and that migrates "project.json" based projects to "csproj" based projects. Please see the public documentation for more information.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, HTML, PowerShell, Shell, CMake, JavaScript, Groovy, CSS, F#, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: gulp, gulp-concat, gulp-cssmin, gulp-uglify, rimraf
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Assets/DesktopTestProjects/AutoAddDesktopReferencesDuringMigrate/Program.cs, src/Assets/DesktopTestProjects/TestAppWithFrameworkAssemblies/ProjectA/Program.cs, src/Assets/DesktopTestProjects/TestAppWithFrameworkAssemblies/ProjectB/Helper.cs, src/Assets/NonRestoredTestProjects/AppWithProjectDependencyAsTarget/TestApp/Program.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/cli-migrate/blob/master/README.md
- README SHA: bec11e548ce81e78f83d4588adb8ad46f1ca4933
- Manifests: src/Assets/TestProjects/ProjectJsonWebTemplate/package.json, src/Assets/TestProjects/WebAppWithMissingFileInPublishOptions/package.json
- Sampled source files: src/Assets/DesktopTestProjects/AutoAddDesktopReferencesDuringMigrate/Program.cs, src/Assets/DesktopTestProjects/TestAppWithFrameworkAssemblies/ProjectA/Program.cs, src/Assets/DesktopTestProjects/TestAppWithFrameworkAssemblies/ProjectB/Helper.cs, src/Assets/NonRestoredTestProjects/AppWithProjectDependencyAsTarget/TestApp/Program.cs
- Git tree state: captured
- Evidence fingerprint: 7f289704ef4400a3c72c333d3fb603c3a2eb0f8922b387b03eaf0b28e97b3ce8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
