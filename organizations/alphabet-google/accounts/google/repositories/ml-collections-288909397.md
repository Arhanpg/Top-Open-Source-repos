# google/ml_collections

- Company: Alphabet (Google)
- GitHub account: [https://github.com/google](https://github.com/google)
- Mapping status: verified
- Repository: [google/ml_collections](https://github.com/google/ml_collections)
- Default branch: master
- README: [Open upstream README](https://github.com/google/ml_collections/blob/master/README.md)
- README blob SHA: 25af9bac54c6f58cf5922e6b9b5c6e85074e5e2f
- README bytes captured: 21148
- README truncated at capture limit: False
- Repository ID: 288909397
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

ML Collections is a library of Python Collections designed for ML use cases.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T12:32:35+00:00

### Short excerpt (up to 300 words)

> Dot-based access to fields. from ml_collections import config_dict

### README headings

- ML Collections
- ConfigDict
- Features
- Basic Usage
- FrozenConfigDict
- Converting between `FrozenConfigDict` and `ConfigDict`:
- FieldReferences and placeholders
- Lazy computation
- Addition is lazily computed for FieldReferences so changing ref will change
- the value that is used to compute add_ten.
- No lazy evaluatuations because we didn't use get_ref()
- This will lazily evaluate ONLY config.integer_field
- This will lazily evaluate ONLY config.float_field
- This will lazily evaluate BOTH config.integer_field and config.float_Field
- Changing lazily computed values
- Cycles
- One-way references
- Advanced usage
- Both operands can be references
- Equality checking
- True because FrozenConfigDict converts lists to tuples
- False because == distinguishes the underlying difference
- False because == distinguishes these types
- But eq_as_configdict() treats both as ConfigDict, so these are True:
- Equality checking with lazy computation
- True because all computed values are the same
- Locking and copying
- Locking prohibits the addition and deletion of new fields but allows
- modification of existing values.
- Get a copy of the config dict.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> Dot-based access to fields.

### Getting started and usage: Basic Usage

> from ml_collections import config_dict

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 344,004 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: PyYAML, absl-py, pyink, pylint, pytest, pytest-xdist
- docs/Makefile (capture: captured)
- docs/requirements.txt (capture: captured) — dependency clues: nbsphinx, recommonmark, sphinx, sphinx_rtd_theme

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 1035
- Forks at capture: 57
- Last updated: 2026-12-03T17:16:17Z
- Last pushed: 2026-12-01T16:23:37Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/google/ml_collections)
- [README](https://github.com/google/ml_collections/blob/master/README.md)
- [Issues](https://github.com/google/ml_collections/issues)
- [Releases](https://github.com/google/ml_collections/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
