# rapidsai/dependency-file-generator

- Company: NVIDIA
- Account: rapidsai
- Repository: https://github.com/rapidsai/dependency-file-generator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T02:19:06+00:00

## Project purpose

rapids-dependency-file-generator is a Python CLI tool that generates conda environment, requirements, and constraints files, and updates pyproject.toml and Rattler recipe.yaml files from a single YAML file, typically named dependencies.yaml.

## Why this project is used

rapids-dependency-file-generator is a Python CLI tool that generates conda environment, requirements, and constraints files, and updates pyproject.toml and Rattler recipe.yaml files from a single YAML file, typically named dependencies.yaml.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @semantic-release/exec, @semantic-release/git, PyYAML, jsonschema, numpy, scipy, semantic-release, tomlkit
- Build/package tools: npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/rapids_dependency_file_generator/__init__.py, src/rapids_dependency_file_generator/_cli.py, src/rapids_dependency_file_generator/_config.py, src/rapids_dependency_file_generator/_constants.py

## Setup and usage

- Installation: rapids-dependency-file-generator is available on PyPI. To install, run:
- Installation: pip install rapids-dependency-file-generator
- Usage: When rapids-dependency-file-generator is invoked, it will read a dependencies.yaml file from the current directory and generate children dependency files.
- Usage: The dependencies.yaml file has the following characteristics:
- Usage: - it is intended to be committed to the root directory of repositories
- Usage: - it can define matrices that enable the output dependency files to vary according to any arbitrary specification (or combination of specifications), including CUDA version, machine architecture, Python version, etc.
- Usage: - it contains bifurcated lists of dependencies based on the dependency's purpose (i.e. build, runtime, test, etc.). The bifurcated dependency lists are merged according to the description in the _"How Dependency Lists Are Merged"_ section below.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/rapidsai/dependency-file-generator/blob/main/README.md
- README SHA: 8132faf7e33c6c435b46968b587aebac44dcd185
- Manifests: package.json, pyproject.toml, docs/Makefile, tests/examples/nested-pyproject/pyproject.toml, tests/examples/overlapping-deps/output/expected/pyproject.toml, tests/examples/pyproject_matrix/output/expected/pyproject.toml
- Sampled source files: src/rapids_dependency_file_generator/__init__.py, src/rapids_dependency_file_generator/_cli.py, src/rapids_dependency_file_generator/_config.py, src/rapids_dependency_file_generator/_constants.py
- Git tree state: captured
- Evidence fingerprint: b38de6682ed7ceb8cf0d238012ecc31896a227c23ca64632e225e2daa619dc6c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
