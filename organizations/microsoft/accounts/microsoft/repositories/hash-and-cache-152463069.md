# microsoft/hash-and-cache

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/hash-and-cache](https://github.com/microsoft/hash-and-cache)
- Default branch: master
- README: [Open upstream README](https://github.com/microsoft/hash-and-cache/blob/master/README.md)
- README blob SHA: 04297f1b087975eea59ddf100763cfddf7e499b9
- README bytes captured: 558
- README truncated at capture limit: False
- Repository ID: 152463069
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Allows you to wrap caching behavior around an arbitrary command.  It will take in a list of source files, generate a hash, then check a cache (stored in Azure Storage) to see if those inputs have been seen before.  If so it will download the cached outputs instead of running the command.  If no cache is found matching the hash it will run the command instead.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T08:47:57+00:00

### Short excerpt (up to 300 words)

> No README excerpt captured. Use the upstream README link.

### README headings

- Hash and Cache

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

No selected README section excerpts were captured.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 26,866 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/npm/package.json (capture: captured) — dependency clues: azure-storage, glob, mkdirp, tar
- src/vsts/buildAndReleaseTask/package.json (capture: captured) — dependency clues: azure-storage, glob, mkdirp, tar, vsts-task-lib

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 8
- Forks at capture: 10
- Last updated: 2026-10-13T20:59:01Z
- Last pushed: 2023-07-11T17:36:29Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/hash-and-cache)
- [README](https://github.com/microsoft/hash-and-cache/blob/master/README.md)
- [Issues](https://github.com/microsoft/hash-and-cache/issues)
- [Releases](https://github.com/microsoft/hash-and-cache/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
