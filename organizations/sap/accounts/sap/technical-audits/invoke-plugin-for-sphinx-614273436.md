# SAP/invoke-plugin-for-sphinx

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/invoke-plugin-for-sphinx
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:25:13+00:00

## Project purpose

This is a plugin which allows the documentation of invoke tasks with sphinx autodoc. An invoke task looks like a normal function but the @task decorator creates a Task object behind the scenes. Documenting these with autodoc can lead to errors or unexpected results.

## Why this project is used

A plugin for Sphinx which let's you document invoke tasks.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: invoke, sphinx, typing-extensions
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: invoke_plugin_for_sphinx/__init__.py, invoke_plugin_for_sphinx/_plugin.py

## Setup and usage

- Installation: pip install invoke-plugin-for-sphinx, that's it.
- Usage: Add the plugin to the extensions list:
- Usage: extensions = ["invoke_plugin_for_sphinx"]
- Usage: Then you can use .. automodule:: as usual.
- Usage: Behind the scenes, the function documenter of autodoc is extended to also handle tasks equal to functions.
- Usage: Therefore the same configurations, limitations and features apply.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/invoke-plugin-for-sphinx/blob/main/README.md
- README SHA: 529c1c3df6c9b0cdacc3116ec3478b206a60d13a
- Manifests: pyproject.toml
- Sampled source files: invoke_plugin_for_sphinx/__init__.py, invoke_plugin_for_sphinx/_plugin.py
- Git tree state: captured
- Evidence fingerprint: 9cfba2742ceafb89b72ab57734e628dcda0c180e1490ea6bd4a8cecf2fcc6024

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
