# google/visualblocks

- Company: Alphabet (Google)
- GitHub account: [https://github.com/google](https://github.com/google)
- Mapping status: verified
- Repository: [google/visualblocks](https://github.com/google/visualblocks)
- Default branch: main
- README: [Open upstream README](https://github.com/google/visualblocks/blob/main/README.md)
- README blob SHA: de10da2034fb8e1b114b8799821d1143bc17fa71
- README bytes captured: 10385
- README truncated at capture limit: False
- Repository ID: 621035078
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Visual Blocks for ML is a Google visual programming framework that lets you create ML pipelines in a no-code graph editor. You – and your users – can quickly prototype workflows by connecting drag-and-drop ML components, including models, user inputs, processors, and visualizations.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T20:03:43+00:00

### Short excerpt (up to 300 words)

> $ python3 -m pip **Node Graph Editor** The

### README headings

- Visual Blocks: Visual Prototyping of AI Pipelines
- Components
- Visual Blocks in Google Colaboratory
- For Users
- Step 1: Install Visual Blocks
- Step 2: Write an inference function
- Step 2b (optional): Register inference functions dynamically
- inference_function_type could be `generic`, `text_to_text`, or `text_to_tensors`.
- Step 3: Import Visual Blocks and start server
- Pass each inference function in the Visual Blocks server
- when not using the decorator function
- You can also pass multiple functions:
- server = visualblocks.Server(generic=(my_fn1, my_fn2), text_to_text=(my_fn3))
- Do not pass inference functions in the Visual Blocks server
- when using the decorator function
- Step 4: Display Visual Blocks UI
- Step 5: Share the notebook
- For Developers
- Build and Upload Package to TestPyPI
- Install `build`.
- Install `twine`, and make sure its binary is in your PATH.
- Visual Blocks in Class
- Related Publications
- Contributions
- Note

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install `build`.

> $ python3 -m pip

### Architecture and design: Components

> **Node Graph Editor** The

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 24,304 |
| Python | 14,682 |
| JavaScript | 14,239 |
| Shell | 368 |
| Handlebars | 153 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- custom_nodes/package.json (capture: captured) — dependency clues: @changesets/cli, prettier, turbo
- python/pyproject.toml (capture: captured) — dependency clues: Flask, ipython, portpicker
- custom_nodes/apps/devserver/package.json (capture: captured) — dependency clues: @visualblocks/gemini, @visualblocks/utility-nodes, express
- custom_nodes/examples/image_grid/package.json (capture: captured) — dependency clues: esbuild, lit, npm-watch
- custom_nodes/examples/make_uppercase/package.json (capture: captured) — dependency clues: esbuild, lit, npm-watch
- custom_nodes/examples/make_uppercase_vanilla/package.json (capture: captured) — dependency clues: esbuild

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 1371
- Forks at capture: 175
- Last updated: 2026-11-21T04:34:03Z
- Last pushed: 2026-07-01T01:30:57Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/google/visualblocks)
- [README](https://github.com/google/visualblocks/blob/main/README.md)
- [Issues](https://github.com/google/visualblocks/issues)
- [Releases](https://github.com/google/visualblocks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
