# amazon-science/common-fate-fishbowl

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/common-fate-fishbowl
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T21:43:35+00:00

## Project purpose

Synthetic video segmentation dataset used for object-centric representation learning.

## Why this project is used

Synthetic video segmentation dataset used for object-centric representation learning.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: chroma-js, click, executor, express, imageio, lib-r-math.js, multer, numpy, puppeteer, pycocotools, shuffle-array, torch, tqdm
- Build/package tools: Docker build configuration, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: server.js, client.js, generate_random_aquarium_configurations.py, generate_single_object_configurations.py

## Setup and usage

- Installation: Download the following folders from the WebGLSamples repository https://github.com/WebGLSamples/WebGLSamples.github.io.
- Installation: jquery-ui-1.8.2.custom
- Installation: Put them in the basedir of this repository. Now apply the patch to the files in the aquarium folder.
- Installation: git apply aquarium/patch
- Installation: Now install the dependencies.
- Usage: To run the aquarium, use a static webserver to serve from the repositories root
- Usage: directory and point your web browser to the respective url:
- Usage: To record a dataset, you have to

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/common-fate-fishbowl/blob/main/README.md
- README SHA: ab46ca1c4116babef2ffab1fca69d378d4a15830
- Manifests: Dockerfile, package.json, requirements.txt
- Sampled source files: server.js, client.js, generate_random_aquarium_configurations.py, generate_single_object_configurations.py
- Git tree state: captured
- Evidence fingerprint: 8e2ef6e074494d9bb58eb3709325acbbbd4ee79416abe33eb1c41abc2d2026d2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
