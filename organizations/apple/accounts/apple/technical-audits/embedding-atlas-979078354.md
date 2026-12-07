# apple/embedding-atlas

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/embedding-atlas
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T02:17:46+00:00

## Project purpose

Embedding Atlas is a tool that provides interactive visualizations for large embeddings and their metadata. You can visualize, cross-filter, and search across your data.

## Why this project is used

Embedding Atlas is a tool that provides interactive visualizations for large embeddings. It allows you to visualize, cross-filter, and search embeddings and metadata.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Rust, Svelte, Python, JavaScript, WGSL, HTML, Jupyter Notebook, CSS, Shell, Vue
- Frameworks/libraries: Unknown / not established
- Dependency names: @embedding-atlas/utils, @embedding-atlas/viewer, @microsoft/api-extractor, @sveltejs/vite-plugin-svelte, @tsconfig/svelte, @types/d3-color, @uwdata/mosaic-core, @uwdata/mosaic-sql, @uwdata/vgplot, @webgpu/types, accelerate, anywidget, click, cryptography, d3-color, duckdb, fast-kde, fastapi, inquirer, litellm, llvmlite, narwhals, pandas, platformdirs, prettier, prettier-plugin-svelte, publint, pyarrow, quickselect, sentence-transformers, simplify-js, stemmer, streamlit-component-lib, svelte, svelte-check, tqdm, typescript, umap-learn, uvicorn, uvloop, vite, vite-plugin-dts, vite-plugin-wasm, vitefu, vitest, websockets
- Build/package tools: Cargo manifest, npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/backend/src/anywidget/index.ts, packages/component/src/lib/embedding_view/worker/index.ts, packages/component/src/lib/index.ts, packages/density-clustering/density_clustering/src/lib.rs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/apple/embedding-atlas/blob/main/README.md
- README SHA: dff74cad5e7f66e6238f8e852ed3d32551ff18de
- Manifests: Cargo.toml, package.json, pyproject.toml, packages/backend/package.json, packages/backend/pyproject.toml, packages/component/package.json
- Sampled source files: packages/backend/src/anywidget/index.ts, packages/component/src/lib/embedding_view/worker/index.ts, packages/component/src/lib/index.ts, packages/density-clustering/density_clustering/src/lib.rs
- Git tree state: captured
- Evidence fingerprint: 7366144df86a1d944bff26135e681a13dec27678c24c88a9bbb55b3f4c7cbf1f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
