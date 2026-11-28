# dotnet/Nerdbank.GitVersioning

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/Nerdbank.GitVersioning
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T21:08:22+00:00

## Project purpose

﻿# Nerdbank.GitVersioning

## Why this project is used

Stamp your assemblies, packages and more with a unique version generated from a single, simple version.json file and include git commit IDs for non-official builds.

## Core features

- Ensure unique versions generated for every git commit that conform to semantic versioning.: Ensure unique versions generated for every git commit that conform to semantic versioning.
  - Evidence: README.md#Features
- Optional CLI tool calculates versions and backtracks from a computed version to its source git commit.: Optional CLI tool calculates versions and backtracks from a computed version to its source git commit.
  - Evidence: README.md#Features
- MSBuild and NPM integration to automatically stamp various packaging and executables with the computed version. MSBuild integration includes ThisAssembly class : MSBuild and NPM integration to automatically stamp various packaging and executables with the computed version. MSBuild integration includes ThisAssembly class generation that provides your code with runtime access to all kinds of version information, strong name keys, etc.
  - Evidence: README.md#Features
- Gives you control over the base version number, placement for the git 'height' incrementing integer, and the prerelease label identifiers via a version.json fil: Gives you control over the base version number, placement for the git 'height' incrementing integer, and the prerelease label identifiers via a version.json file.
  - Evidence: README.md#Features
- Update cloud build names with version number for easy correlation.: Update cloud build names with version number for easy correlation.
  - Evidence: README.md#Features
- Cross platform. Runs everywhere .NET runs.: Cross platform. Runs everywhere .NET runs.
  - Evidence: README.md#Features
- Source-preview adapters bring the same version calculation to Rust/Cargo, Go,: Source-preview adapters bring the same version calculation to Rust/Cargo, Go,
  - Evidence: README.md#Features

## Technology stack

- Languages: C#, Rust, PowerShell, Java, Go, TypeScript, JavaScript, Dockerfile, Batchfile, Visual Basic .NET
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file, Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: go/cmd/nbgv-go/main.go, src/nerdbank-gitversioning-rs/cargo-nbgv/src/main.rs, src/nerdbank-gitversioning-rs/nbgv/src/main.rs, src/nerdbank-gitversioning-rs/src/cloud_build_services/mod.rs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/Nerdbank.GitVersioning/blob/main/README.md
- README SHA: bb25f1d0f3a967e782a7a59dd1f34437b33413fc
- Manifests: .devcontainer/Dockerfile, go/go.mod, java/build.gradle, java/adapter-core/build.gradle, java/gradle-plugin/build.gradle, java/maven-extension/build.gradle
- Sampled source files: go/cmd/nbgv-go/main.go, src/nerdbank-gitversioning-rs/cargo-nbgv/src/main.rs, src/nerdbank-gitversioning-rs/nbgv/src/main.rs, src/nerdbank-gitversioning-rs/src/cloud_build_services/mod.rs
- Git tree state: captured
- Evidence fingerprint: 07fefc0f43ce7cd9221668aacc717b1081ab5cea0d00decdfcd556c24ab8fc01

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
