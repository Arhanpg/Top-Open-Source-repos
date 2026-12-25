# awslabs/aws-icons-for-plantuml

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-icons-for-plantuml
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:26:53+00:00

## Project purpose

Copyright 2020 Amazon.com, Inc. or its affiliates. All Rights Reserved. SPDX-License-Identifier: MIT (For details, see https://github.com/awslabs/aws-plantuml-icons/blob/main/LICENSE) -->

## Why this project is used

PlantUML sprites, macros, and other includes for Amazon Web Services services and resources

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, JavaScript, CSS, Jinja
- Frameworks/libraries: Unknown / not established
- Dependency names: jinja2, lxml, pillow, pyyaml
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/site_assets/app.js, scripts/awsicons/icon.py, scripts/generate_site.py, scripts/http_server_cors.py

## Setup and usage

- Getting Started: In order to incorporate and use the _AWS Icons for PlantUML_ resources, !include statements are added to your diagrams. A common include file/URL defines the base colors, styles, and characteristics for the diagram. Then additional configuration files can be added to further customize the diagram, followed by the elements used in the diagram.
- Getting Started: To get started, include the AWSCommon.puml file from the dist directory in each .puml file or PlantUML diagram. This can be referenced by a URL directly to this repository, or by including the file locally. To use this repository, use the following:
- Getting Started: !include https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/ v23.1 /dist/AWSCommon.puml
- Getting Started: or this if defining the URL:
- Getting Started: !define AWSPuml https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/ v23.1 /dist
- Getting Started: This references the latest _GitHub release_ version of the referenced file from GitHub when an Internet connection is available. It is recommended _not_ to use the main branch, but instead a specific release version. The examples below reference the current _v23.1_ release.
- Getting Started: All examples reference _main_ and are designed with the most recent files. For consistency of UML diagrams when referencing the files directly via GitHub and not generated locally, it is recommended to use a specific release version.
- Getting Started: !include path/to/AWSCommon.puml

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-icons-for-plantuml/blob/main/README.md
- README SHA: 255d77321357e7a92f09a4bfa0ea6b451ac5b555
- Manifests: pyproject.toml
- Sampled source files: scripts/site_assets/app.js, scripts/awsicons/icon.py, scripts/generate_site.py, scripts/http_server_cors.py
- Git tree state: captured
- Evidence fingerprint: 94de81cfcd62214769256bdc12a1fde49b0994c4b6e55d33525b72066eeae597

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
