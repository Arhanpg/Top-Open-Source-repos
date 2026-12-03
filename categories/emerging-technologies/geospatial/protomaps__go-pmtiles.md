---
repository: protomaps/go-pmtiles
url: https://github.com/protomaps/go-pmtiles
category: emerging-technologies
subcategory: geospatial
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, go.mod and three-clause BSD-style LICENSE inspected
---

# protomaps/go-pmtiles

**GitHub:** [https://github.com/protomaps/go-pmtiles](https://github.com/protomaps/go-pmtiles)  
**Category:** Emerging technologies / geospatial tile archives  
**Default branch:** `main`  
**Audit status:** Manual static review of the PMTiles utility CLI, Go dependencies, remote storage integrations and license. No archive was created, served or validated.

## Technology stack

- **Language/runtime:** Go; `go.mod` declares Go 1.25.0.
- **Project type:** CLI and Go package for creating and working with PMTiles archives.
- **Storage integrations:** Dependencies include AWS S3, Azure Blob, Google Cloud Storage and Go Cloud abstractions.
- **Geospatial libraries:** Dependencies include `paulmach/orb`, Roaring bitmaps and supporting archive/compression/storage packages.
- **CLI/build:** Go executable with GoReleaser build configuration and Dockerfile.
- **License:** Three-clause BSD-style license (BSD-3-Clause).

## Core features

- Creates PMTiles archives from tile data.
- Provides commands to inspect and work with existing archives.
- Distributes single-file platform binaries through GitHub releases.
- Offers a Go package API in addition to the command-line utility.
- Includes storage integration dependencies for cloud object stores and local/archive workflows.
- Uses the PMTiles file format maintained by the Protomaps project.

## Why and how it is useful

go-pmtiles is useful for packaging map tiles into portable archives that are easier to distribute, cache and serve than a directory containing many individual tile files. It is relevant to offline maps, static geospatial hosting and map infrastructure built around the PMTiles format.

## Evidence and verification status

- [Upstream README](https://github.com/protomaps/go-pmtiles/blob/main/README.md)
- [Go module](https://github.com/protomaps/go-pmtiles/blob/main/go.mod)
- [LICENSE](https://github.com/protomaps/go-pmtiles/blob/main/LICENSE)
- [PMTiles format project](https://github.com/protomaps/PMTiles)
- Verified: single-file archive utility positioning, CLI/API availability, Go version, cloud-storage dependency families and BSD-style license conditions.
- **Format caveat:** PMTiles is a distinct archive format; readers/servers must support the relevant PMTiles format version. Do not assume a PMTiles file is interchangeable with an MBTiles SQLite database or a directory of XYZ tiles.
- **Storage caveat:** The presence of cloud SDK dependencies does not mean credentials, bucket permissions or remote consistency are configured automatically. Apply least-privilege access to object storage.
- Not verified: archive correctness, tile coverage, remote storage behavior, map rendering, throughput or compatibility with a particular PMTiles reader.
