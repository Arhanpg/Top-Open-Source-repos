# aws-samples/sample-api-proxy-for-multi-region-location-service

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-api-proxy-for-multi-region-location-service](https://github.com/aws-samples/sample-api-proxy-for-multi-region-location-service)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-api-proxy-for-multi-region-location-service/blob/main/README.md)
- README blob SHA: 3f9f85cc7749c66bd6c41ac7f0647a6bdc374593
- README bytes captured: 53052
- README truncated at capture limit: False
- Repository ID: 1310755086
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A server-side proxy for Amazon Location Service that keeps API keys off the client and routes address search and map requests to the ALS region matching each user's country.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-20T19:10:15+00:00

### Short excerpt (up to 300 words)

> **API Keys Stay Off Browser ├── Address search 1. An AWS account **CORS (/api)** — With

### README headings

- Amazon Location Service Proxy
- Highlights
- Features
- How Multi-Region Routing Works
- Architecture
- Map data attribution
- API protection & security notes
- API endpoints
- Prerequisites
- Environment Variables
- The Country→Region Mapping File
- Country resolution (`COUNTRY_RESOLVER`)
- Updating the country boundary data
- Identify a place by clicking the map
- Map label language
- The cheap path for a language-only change
- Deployment
- 0. Create the mapping file
- then edit config/country-region-map.json for your regions/countries
- 1. Create the per-region API Keys and store them in Secrets Manager
- 2. Generate and deploy the CloudFront map-tile proxy
- 3. Run the application
- Locally
- (mapping file already created in step 0; the "*"-marked region is the home region)
- Production (CloudFront + ALB + ECS Fargate)
- Log in to ECR
- Build and push (config/country-region-map.json must exist — it is baked into the image)
- 4. Optional: edge rate limiting with AWS WAF
- App / API distribution
- Map-tile distribution (higher limit; tune to your traffic)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Highlights

> **API Keys Stay Off

### Architecture and design: Architecture

> Browser ├── Address search

### Technology and requirements: Prerequisites

> 1. An AWS account

### Limitations and security: API protection & security notes

> **CORS (/api)** — With

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 276,530 |
| HTML | 45,230 |
| Shell | 9,292 |
| Dockerfile | 795 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- package.json (capture: captured) — dependency clues: express

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-09-08T15:08:19Z
- Last pushed: 2026-12-18T07:15:53Z
- Topics: address-autocomplete, amazon-location-service, api-key-security, api-proxy, aws-sample, geocoding, maplibre-gl, maps, multi-region, reverse-geocoding, serverless-proxy

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-api-proxy-for-multi-region-location-service)
- [README](https://github.com/aws-samples/sample-api-proxy-for-multi-region-location-service/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-api-proxy-for-multi-region-location-service/issues)
- [Releases](https://github.com/aws-samples/sample-api-proxy-for-multi-region-location-service/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
