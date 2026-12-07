# microsoft/python-import-mocker

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/python-import-mocker](https://github.com/microsoft/python-import-mocker)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/python-import-mocker/blob/main/README.md)
- README blob SHA: fc52d195ccc64bd57d54259bbeb536fe6c6b93a7
- README bytes captured: 7551
- README truncated at capture limit: False
- Repository ID: 447375128
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Easily import a module and mock its dependencies in an isolated way.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T12:45:33+00:00

### Short excerpt (up to 300 words)

> pip install import-mocker

### README headings

- Python Import Mocker
- Quick Start
- Install
- Mock imports
- Verify behavior on mocked modules
- Reset mocked modules
- Execute code within a mocked module context
- Rationale
- ***** SOURCE CODE *****
- FILE: A.py
- FILE: B.py
- ***** TESTS *****
- FILE: test_a.py
- We need to mock B, and C, and the real version of D
- FILE: test_b.py
- We need to mock only D, and need the real version of C
- Example
- ***** SOURCE CODE *****
- FILE: A.py
- FILE: B.py
- ***** TESTS USING PYTHON IMPORT MOCKER *****
- FILE: test_a.py
- We need to mock B and C
- FILE: test_b.py
- We need to mock only D, and need the real version of C
- API
- `import_module(module_to_import: str)`
- `import_modules(modules_to_import: List[str])`
- `execute(function, *args, **kwargs)`
- `get_mocks()`

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install

> pip install import-mocker

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 9,278 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 13
- Forks at capture: 4
- Last updated: 2023-06-24T08:47:38Z
- Last pushed: 2022-05-19T22:57:50Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/python-import-mocker)
- [README](https://github.com/microsoft/python-import-mocker/blob/main/README.md)
- [Issues](https://github.com/microsoft/python-import-mocker/issues)
- [Releases](https://github.com/microsoft/python-import-mocker/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
