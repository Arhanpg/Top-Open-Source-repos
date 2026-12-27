# awslabs/osml-imagery-io

- Company: Amazon
- GitHub account: [https://github.com/awslabs](https://github.com/awslabs)
- Mapping status: official-directory-listed
- Repository: [awslabs/osml-imagery-io](https://github.com/awslabs/osml-imagery-io)
- Default branch: main
- README: [Open upstream README](https://github.com/awslabs/osml-imagery-io/blob/main/README.md)
- README blob SHA: 6c1948b59c7d37fb191c0fb8ad235df53d7e92e0
- README bytes captured: 12674
- README truncated at capture limit: False
- Repository ID: 1213657386
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

High-performance read/write for NITF, GeoTIFF, JPEG 2000, and more. Rust core with Python bindings — pip install, no complex dependencies.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-27T20:24:14+00:00

### Short excerpt (up to 300 words)

> pip install osml-imagery-io from Please do not open

### README headings

- OversightML Imagery IO
- Why This Library
- What This Library is Not
- Quick Start
- Inspect metadata without reading pixels
- Read an image as a NumPy array, careful this is the whole image
- Read a single windowed region, much more practical
- Save to any supported format — inferred from extension
- Iterate over tiles for memory-efficient processing of large images
- Full Format Access
- Format Specific Features
- NITF / NSIF
- TIFF / GeoTIFF / COG
- DTED (Digital Terrain Elevation Data)
- Other Formats
- Cloud-Native Access
- Build a tile index (works for NITF, TIFF, JPEG 2000)
- Open tiles directly from S3 — only fetches the bytes you need
- Using from Rust
- Documentation
- Development
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start

> pip install osml-imagery-io from

### Limitations and security: Security

> Please do not open

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 4,470,034 |
| Python | 1,891,548 |
| Kaitai Struct | 593,956 |
| Shell | 82,551 |
| Jupyter Notebook | 57,042 |
| Handlebars | 870 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: fsspec, furo, myst-parser, numpy, pyarrow, sphinx, sphinx-autodoc-typehints, sphinxcontrib-mermaid, virtualizarr, zarr
- docs/Makefile (capture: captured)
- fuzz/Cargo.toml (capture: captured) — dependency clues: libfuzzer-sys, osml-imagery-io, serde_json
- crates/osml-imagery-io-py/Cargo.toml (capture: captured) — dependency clues: bytes, numpy, osml-imagery-io, pyo3, serde_json, tempfile
- crates/osml-imagery-io/Cargo.toml (capture: captured) — dependency clues: arrow-array, arrow-buffer, arrow-schema, bytes, criterion, memmap2, ndarray, osml-libjpeg-turbo-sys, osml-libtiff-sys, osml-openjpeg-sys, png, proptest, rayon, serde, serde-saphyr, serde_json, tempfile, thiserror

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 11
- Forks at capture: 2
- Last updated: 2026-12-22T15:19:17Z
- Last pushed: 2026-12-24T21:33:59Z
- Topics: cloud-optimized-geotiff, geospatial, geotiff, jpeg2000, nitf, numpy, python, remote-sensing, rust, satellite-imagery, zarr

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/awslabs/osml-imagery-io)
- [README](https://github.com/awslabs/osml-imagery-io/blob/main/README.md)
- [Issues](https://github.com/awslabs/osml-imagery-io/issues)
- [Releases](https://github.com/awslabs/osml-imagery-io/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
