# Tencent/LightDiffusionFlow

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/LightDiffusionFlow
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T02:26:30+00:00

## Project purpose

**English** | **中文**

## Why this project is used

This extension is developed for AUTOMATIC1111's Stable Diffusion web UI that provides import/export options for parameters.

## Core features

- Export/Import web UI parameters with a single file (images, inputs, sliders, checkboxes etc.) .: Export/Import web UI parameters with a single file (images, inputs, sliders, checkboxes etc.) .
  - Evidence: README.md#Capabilities
- Support parsing png info from image and restoring parameters back to the web UI.: Support parsing png info from image and restoring parameters back to the web UI.
  - Evidence: README.md#Capabilities
- Supported extensions:: Supported extensions:
  - Evidence: README.md#Capabilities
- In theory, it can support any plugin. (Except for certain plugin images, as they require the corresponding elem_id to be provided.): In theory, it can support any plugin. (Except for certain plugin images, as they require the corresponding elem_id to be provided.)
  - Evidence: README.md#Capabilities

## Technology stack

- Languages: JavaScript, Python, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: install.py, javascript/state.app.js, javascript/state.constants.js, javascript/state.core.js

## Setup and usage

- Usage: In the SD Web UI, configure the desired options, and click the "Export" button to export a flow file that records the current parameters.
- Usage: In the SD Web UI, click the "FileBox", select the corresponding flow file, and import the parameters from the file.
- Usage: You can also directly drag and drop the flow file into the "FileBox" for importing.
- Usage: **Currently, the plugin supports SD WebUI versions v1.5 and above, and compatibility testing for earlier versions has not been conducted.**
- Usage: **If not due to compatibility issues with essential functionalities, it is strongly recommended to upgrade to version v1.6 or above before using this plugin!**

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/LightDiffusionFlow/blob/master/README.md
- README SHA: ccaf6fc0998b7a9313b4829030a27e46ca3affda
- Manifests: none
- Sampled source files: install.py, javascript/state.app.js, javascript/state.constants.js, javascript/state.core.js
- Git tree state: captured
- Evidence fingerprint: 7fb55ce2ca5a6353cff1bb4f33ab63117c1ddcdb82aadd7e19055b6faae0e006

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
