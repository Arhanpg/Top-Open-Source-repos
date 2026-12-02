---
repository: protomaps/pmtiles
url: https://github.com/protomaps/pmtiles
category: emerging-technologies
subcategory: geospatial
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P3 / T2 / E1 / Production-oriented.
---

# protomaps/pmtiles

**GitHub:** [https://github.com/protomaps/pmtiles](https://github.com/protomaps/pmtiles)  
**Category:** emerging-technologies / geospatial  
**Source-report category:** 20. Other Valuable and Emerging Categories  
**Stars in report (2026-12-02):** 3,300  
**License in report:** BSD-3-Clause (code) / CC0 Public Domain (spec)  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Single-file Hilbert-ordered pyramid archive format (Spec v3) enabling serverless planet-scale interactive vector/raster/terrain maps directly from static object storage (S3, Cloudflare R2, VersityGW) via HTTP Range requests— eliminating custom tile servers and proprietary map API bills.

## Why it is useful

Clean cloud-native format engineering that, as documented by Protomaps, shifts commercial map-API spend to commodity static object storage while preserving full GDPR/offline privacy.

## Core features

Open v3 Hilbert-curve tile pyramid spec (including RGB terrain elevation tiles); multi-language implementations (js/, python/, cpp/, serverless/ for AWS Lambda & Cloudflare Workers) + go-pmtiles single binary (33.5k GitHub Package pulls); drop-in plugins for MapLibre GL JS, Leaflet, and OpenLayers; browser pmtiles.io archive inspector.

## Technology stack

TypeScript/JS (v4.3.1), Python (3.8.1), C++, Go 1.25 (go-pmtiles, rs/cors), AWS/Cloudflare serverless adapters, GDAL/tippecanoe ingestion.

## Architecture

Packs hierarchical tile directories ordered along a Hilbert curve into one static blob so browser clients resolve any (z, x, y) tile via HTTP byte-range fetches.

## Installation and quick start

Download go-pmtiles binary, run pmtiles convert input.mbtiles output.pmtiles && pmtiles upload output.pmtiles s3://bucket, and load with MapLibre GL JS + pmtiles JS protocol.

## Practical use cases and integration

Self-hosted web/mobile maps, journalism data stories, climate/environmental visualization, and government/enterprise GIS escaping proprietary lock-in.

## Community and trend evidence

3.3k stars, 33.5k go-pmtiles package pulls, daily OpenStreetMap basemap builds (protomaps.com), active community issues/PRs across MapLibre/OpenLayers.

## License and security

BSD-3-Clause implementations + CC0 public-domain specification; active CVE alert: open issue #691 (opened 2 days prior) flags fflate dependency vulnerability (CVE-2026-122146) in the JS package—monitor/patch before production JS bundling.

## Limitations and risks

Requires CORS headers on cloud buckets; known open issues include Firefox Range-request browser caching bug (#272), OpenLayers 10+ breakage (#656), and S3-unsafe Unicode filenames (#490).

## Engineering value score

9.34 / 10 (Usefulness: 9.5 | Popularity: P3 (C:8.4) | Trend: T2 (A:9.0) — U:9.5 P:9.6 I:9.5 Q:9.4 D:9.2 C:8.4 A:9.0 N:9.8 G:9.4 R:9.2).

## Evidence and audit status

Directly browsed protomaps/pmtiles, protomaps/go- pmtiles, releases (v1.31.2), and open issues (github.com/protomaps/pmtiles). README, Go/JS architecture, and active fflate CVE issue verified; runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
