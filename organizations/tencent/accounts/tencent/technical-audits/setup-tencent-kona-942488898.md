# Tencent/setup-tencent-kona

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/setup-tencent-kona
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:43:41+00:00

## Project purpose

**setup-tencent-kona is an extended GitHub setup-java action for supporting Tencent Kona JDK.**

## Why this project is used

An extended GitHub setup-java action for supporting Tencent Kona JDK

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @actions/cache, @actions/core, @actions/exec, @actions/glob, @actions/http-client, @actions/io, @actions/tool-cache, @types/jest, @types/node, @types/semver, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vercel/ncc, eslint, eslint-config-prettier, eslint-plugin-jest, eslint-plugin-node, jest, jest-circus, junit-jupiter-api, prettier, semver, setup-java-maven-example, ts-jest, typescript, xmlbuilder2
- Build/package tools: Gradle build file, npm-compatible manifest, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/auth.ts, src/cache.ts, src/cleanup-java.ts, src/constants.ts

## Setup and usage

- Usage: - java-version: The Java version that is going to be set up. Takes a whole or semver Java version. If not specified, the action will expect java-version-file input to be specified.
- Usage: - java-version-file: The path to a file containing java version. Supported file types are .java-version and .tool-versions. See more details in about .java-version-file.
- Usage: - distribution: _(required)_ Java distribution.
- Usage: - java-package: The packaging variant of the chosen distribution. Possible values: jdk, jre, jdk+fx, jre+fx. Default value: jdk.
- Usage: - architecture: The target architecture of the package. Possible values: x86, x64, armv7, aarch64, ppc64le. Default value: Derived from the runner machine.
- Usage: - jdkFile: If a use-case requires a custom distribution setup-java uses the compressed JDK from the location pointed by this input and will take care of the installation and caching on the VM.
- Usage: - check-latest: Setting this option makes the action to check for the latest available version for the version spec.
- Usage: - cache: Quick setup caching for the dependencies managed through one of the predefined package managers. It can be one of "maven", "gradle" or "sbt".

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/setup-tencent-kona/blob/main/README.md
- README SHA: 3dd117febf9209903d87ab37c9736c5b1f7388fd
- Manifests: package.json, __tests__/cache/gradle1/build.gradle, __tests__/cache/gradle2/build.gradle, __tests__/cache/maven/pom.xml
- Sampled source files: src/auth.ts, src/cache.ts, src/cleanup-java.ts, src/constants.ts
- Git tree state: captured
- Evidence fingerprint: 7757ab57136a0caf73161fcb725bab701bb3255d962b1ae37ae866e508161b12

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
