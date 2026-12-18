# google/angular-directed-graph

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/angular-directed-graph
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:19:20+00:00

## Project purpose

This is a modular component to render an SVG graph of nodes connected by edges.

## Why this project is used

This is a modular component to render an SVG graph of nodes connected by edges.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, HTML, Starlark, SCSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @angular/animations, @angular/bazel, @angular/cdk, @angular/cli, @angular/common, @angular/compiler, @angular/compiler-cli, @angular/core, @angular/forms, @angular/material, @angular/platform-browser, @bazel/typescript, @ngrx/effects, @ngrx/store, dagre, google-closure-library, rxjs, svg-pan-zoom, typescript, zone.js
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: edge_pipe.ts, graph_camera.ts, graph_component.ts, graph_module.ts

## Setup and usage

- Example usage: Create a simple graph using the default rendering options:
- Example usage: export class MyGraph {
- Example usage: node1 = {id: 'Node 1', width: 100, height: 50};
- Example usage: node2 = {id: 'Node 2', width: 100, height: 50};
- Example usage: edge1 = {src: this.node1, dest: this.node2, points: []};
- Example usage: nodes: [this.node1, this.node2],

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/angular-directed-graph/blob/master/README.md
- README SHA: d93e17338ced20251d221296ffd7eb956fa165af
- Manifests: package.json
- Sampled source files: edge_pipe.ts, graph_camera.ts, graph_component.ts, graph_module.ts
- Git tree state: captured
- Evidence fingerprint: a098c508802540738fa1d539694a0c1995a88eb011b8bb048a1350af8bdb136d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
