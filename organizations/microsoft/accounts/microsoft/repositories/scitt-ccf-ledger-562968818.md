# microsoft/scitt-ccf-ledger

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/scitt-ccf-ledger](https://github.com/microsoft/scitt-ccf-ledger)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/scitt-ccf-ledger/blob/main/README.md)
- README blob SHA: c84b1a05a4d792727b2a69c2f8620e62f069a358
- README bytes captured: 5465
- README truncated at capture limit: False
- Repository ID: 562968818
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Supply Chain Integrity Transparency and Trust ledger application using Confidential Consortium Framework (CCF)

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:11:46+00:00

### Short excerpt (up to 300 words)

> The instructions below guide

### README headings

- scitt-ccf-ledger
- Quick start
- Output will show:
- ...
- 2025-11-06T13:10:51.559932Z        100 [info ] CCF/src/host/socket.h:49             | TCP RPC Client listening on 0.0.0.0:8000
- ...
- 2025-11-06T13:11:01.743871Z -0.012 0   [info ] CCF/src/node/rpc/frontend.h:949      | Opening frontend
- 2025-11-06T13:11:01.743882Z -0.012 0   [info ] CCF/src/node/node_state.h:2581       | Service open at seqno 9
- ...
- Use the Python virtual environment that was set up in the previous step
- Use the CLI to submit a test payload
- 2025-11-06 13:19:16.006 | DEBUG    | pyscitt.client:request:469 - POST /entries 303
- 2025-11-06 13:19:18.009 | DEBUG    | pyscitt.client:request:457 - Following 302 redirect to https://localhost:8000/entries/2.13
- 2025-11-06 13:19:20.012 | DEBUG    | pyscitt.client:request:457 - Following 302 redirect to https://localhost:8000/entries/2.13
- 2025-11-06 13:19:20.015 | DEBUG    | pyscitt.client:request:469 - GET https://localhost:8000/entries/2.13 (attempt #3) 200
- 2025-11-06 13:19:20.018 | DEBUG    | pyscitt.client:request:469 - GET /entries/2.13/statement 200
- Registered test/payloads/manifest.spdx.json.sha384.digest.cose as transaction 2.13
- Received output.cose
- 2025-11-06 13:19:16.006 | DEBUG    | pyscitt.client:request:402 - POST /entries?waitForCommit=true 200
- Registered test/payloads/manifest.spdx.json.sha384.digest.cose as transaction 2.13
- Received output.cose
- Supported inputs
- Usage examples
- Development and testing
- Available clients
- Configuration
- Reproducing builds
- Contributing
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> The instructions below guide

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 527,461 |
| C++ | 219,791 |
| Shell | 107,610 |
| JavaScript | 63,257 |
| C# | 22,061 |
| Dockerfile | 8,479 |
| CMake | 7,187 |
| C | 273 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- .devcontainer/Dockerfile (capture: captured)
- app/CMakeLists.txt (capture: captured)
- docker/Dockerfile (capture: captured)
- pyscitt/pyproject.toml (capture: captured)
- pyscitt/setup.py (capture: captured)
- test/requirements.txt (capture: captured) — dependency clues: aiotools, black, boofuzz, ccf, cryptography, httpx, isort, jwcrypto, locust, loguru, matplotlib, mypy, numpy, pandas, polars, pytest, types-jwcrypto

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 50
- Forks at capture: 35
- Last updated: 2026-11-11T23:22:22Z
- Last pushed: 2026-12-04T22:22:08Z
- Topics: ccf, cryptography, scitt, security, supply-chain

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/scitt-ccf-ledger)
- [README](https://github.com/microsoft/scitt-ccf-ledger/blob/main/README.md)
- [Issues](https://github.com/microsoft/scitt-ccf-ledger/issues)
- [Releases](https://github.com/microsoft/scitt-ccf-ledger/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
