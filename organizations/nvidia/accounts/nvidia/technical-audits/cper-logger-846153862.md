# NVIDIA/cper-logger

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cper-logger
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:13:23+00:00

## Project purpose

The purpose of this application is to provide a template for writing new openbmc applications. When using this template, the author should fill this section with some small details about what the app is for, how it should be used, and how one configures it into the build.

## Why this project is used

Daemon for managing CPER logs produced from processor complexes

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Python, C, Meson, BitBake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/cper.cpp, src/cper.hpp, src/cper_entry.cpp, src/cper_entry.hpp

## Setup and usage

- Usage: To use this application, take template-app_git.bb, and put it into an
- Usage: appropriate meta layer (generally meta-machine_name), and rename to your
- Usage: application name in the form of
- Usage: Update the SRC_URI in the bb file to the latest commit from this repo.
- Usage: Open $BBPATH/conf/local.conf and add
- Usage: IMAGE_INSTALL:append = "my-app-name"
- Usage: Then run bitbake, and your application will be included.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cper-logger/blob/develop/README.md
- README SHA: e2e3ee340e207235200e86d1b4742f99b0097377
- Manifests: none
- Sampled source files: src/cper.cpp, src/cper.hpp, src/cper_entry.cpp, src/cper_entry.hpp
- Git tree state: captured
- Evidence fingerprint: c6ebc308dc77e5fb03e3f457acdc854f73c4943a5b073147a35a38308d592016

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
