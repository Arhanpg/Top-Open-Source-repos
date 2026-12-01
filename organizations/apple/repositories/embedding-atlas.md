# Embedding Atlas — Interactive Embedding and Tabular Data Explorer

- **Company association:** Apple
- **Upstream:** [apple/embedding-atlas](https://github.com/apple/embedding-atlas)
- **Default branch inspected:** `main`
- **Review status:** Manual README and package manifest review
- **License:** MIT
- **Evidence:** [README](https://github.com/apple/embedding-atlas/blob/main/README.md) · [package.json](https://github.com/apple/embedding-atlas/blob/main/package.json)

## What the repository is about

Embedding Atlas is a tool for interactive visualization and exploration of large embedding datasets and general tabular data with associated metadata. It combines interactive plots, search, cross-filtering and multimodal column viewers in a reusable application and component toolkit.

## Why researchers and developers use it

Embedding workflows often produce high-dimensional vectors that are difficult to inspect from raw arrays or static plots. Embedding Atlas provides a visual environment for exploring clusters, dense regions, outliers and nearest neighbours, and linking the embedding view to tables and charts. It can also be used for broader tabular-data exploration when the input is not an embedding.

## Core features documented upstream

1. **Automatic clustering and labeling:** interactively visualize and navigate the structure of embedding data.
2. **Density estimation:** kernel-density estimation and density contours help distinguish dense regions and outliers.
3. **Transparency for overlapping points:** order-independent transparency improves visualization of overlapping points.
4. **Search and nearest neighbours:** real-time search for similar data using a query or selected data point.
5. **Large dataset rendering:** README describes smooth visualization at up to a few million points powered by WebGPU.
6. **Linked dashboards and cross-filtering:** standard charts include bar, line, bubble, count plot and eCDF; chart specifications can be composed into custom charts.
7. **Multimodal viewers:** built-in viewers for text, image, audio, numeric, categorical and time columns.
8. **MCP access for AI agents:** agents can query schema, run SQL, create charts and capture screenshots through Model Context Protocol.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Languages / package ecosystems | Python and JavaScript/TypeScript ecosystem; Rust workspace tests are declared in package scripts |
| Python distribution | PyPI package `embedding-atlas` |
| JavaScript distribution | npm package `embedding-atlas` |
| UI frameworks | Svelte 5 dependency; README documents React and Svelte imports |
| Rendering | WebGPU (for the large embedding visualization described by README) |
| Workspace / package manager | npm workspaces at root; development workflow uses npm scripts |
| Additional tooling | Cargo tests for Rust workspace; Python tests run through uv/pytest |
| Root declared dependency | `svelte` 5.58.0; dev dependencies include Prettier and prettier-plugin-svelte |

The package manifest describes a workspace containing component, viewer, UMAP/WASM, density-clustering, backend, docs and example packages.

## Getting started

The README documents Python installation with `pip install embedding-atlas`, a command-line invocation with a dataset path, a Jupyter widget API (`EmbeddingAtlasWidget(df)`) and npm installation for component use. React and Svelte imports are documented separately.

## Limitations and considerations

The “few million points” scale is a maintainer-stated capability, not an independently measured benchmark in this catalogue. Rendering and interaction performance depend on browser, GPU/WebGPU implementation, dataset shape and available device memory. The project supports multiple language bindings and frontends, but this review did not verify every package's current published compatibility matrix.

## Review boundary

This brief is based on the upstream README and root package.json. No dataset was loaded, no charts were rendered and no JS/Python/Rust tests were executed.

## Upstream references

- [Repository](https://github.com/apple/embedding-atlas)
- [README](https://github.com/apple/embedding-atlas/blob/main/README.md)
- [Root package.json](https://github.com/apple/embedding-atlas/blob/main/package.json)
- [Documentation and demo](https://apple.github.io/embedding-atlas)
