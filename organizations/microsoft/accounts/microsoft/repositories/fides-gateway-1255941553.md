# microsoft/fides-gateway

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/fides-gateway](https://github.com/microsoft/fides-gateway)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/fides-gateway/blob/main/README.md)
- README blob SHA: 4f67a3464280ecdd5753d423532edd1145c2d288
- README bytes captured: 32518
- README truncated at capture limit: False
- Repository ID: 1255941553
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A research prototype of an MCP gateway for propagating information-flow control labels and deterministically enforcing policies in agents

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T11:03:38+00:00

### Short excerpt (up to 300 words)

> python gateway.py [--config config.json] flowchart LR Client["MCP Client"]

### README headings

- Fides Gateway
- Usage
- Configuration file
- Per-server fields
- `msal` (Entra ID / WorkIQ)
- `oauth` (GitHub etc.)
- Middleware
- `MetaPrefixTranslationMiddleware`
- `LabelConversionMiddleware`
- `ToolAnnotationsMiddleware`
- `PolicyMiddleware`
- `OutputSchemaMiddleware`
- `StripFastmcpMetaMiddleware`
- `WorkIQLabellingMiddleware`
- `eval_policy`
- Labels in `_meta`
- Resolving labels from Rego: `ifc.label("<jsonpath>")`
- Dynamic paths: rendering JSONPath with `sprintf`
- Pick an argument name dynamically and resolve its label.
- Iterate over a set of argument names and collect each one's label.
- Calling upstream tools from Rego
- Reading the upstream's `serverInfo` from Rego: `upstream.serverInfo()`
- info is e.g. {"name": "workiq-stub", "version": "1.4.2-rc.3", ...}
- Reject any session against an unknown / uncaptured upstream.
- Architecture
- Recommended per-tool policies (`PolicyMiddleware`)
- Tests
- Installing regorus locally
- Code formatting

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Usage

> python gateway.py [--config config.json]

### Architecture and design: Architecture

> flowchart LR Client["MCP Client"]

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 247,770 |
| Open Policy Agent | 2,231 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: anyio, black, fastmcp, jsonpath-rfc9535, jsonschema, mcp, msal, pytest, regorus

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 2
- Forks at capture: 3
- Last updated: 2026-09-30T15:45:07Z
- Last pushed: 2026-11-18T16:20:27Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/fides-gateway)
- [README](https://github.com/microsoft/fides-gateway/blob/main/README.md)
- [Issues](https://github.com/microsoft/fides-gateway/issues)
- [Releases](https://github.com/microsoft/fides-gateway/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
