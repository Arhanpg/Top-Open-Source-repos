# aws-amplify/maplibre-gl-draw-circle

- Company: Amazon
- Account: aws-amplify
- Repository: https://github.com/aws-amplify/maplibre-gl-draw-circle
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T21:16:33+00:00

## Project purpose

This package was forked from mapbox-gl-draw-circle. We originally reached out to @iamanvesh about working together and received no response but are still open to doing so moving forward!

## Why this project is used

Supports drawing/editing a circle on a Mapbox map.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @mapbox/mapbox-gl-draw, @turf/along, @turf/circle, @turf/distance, @turf/helpers, @turf/length, jest
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: index.js, lib/modes/CircleMode.js, lib/modes/DirectModeOverride.js, lib/modes/DragCircleMode.js

## Setup and usage

- Installation: npm install maplibre-gl-draw-circle
- Installation: } from 'maplibre-gl-draw-circle';
- Installation: // userProperties has to be enabled
- Installation: const draw = new MapboxDraw({
- Installation: defaultMode: "draw_circle",
- Installation: userProperties: true,
- Installation: draw_circle : CircleMode,
- Installation: drag_circle : DragCircleMode,

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-amplify/maplibre-gl-draw-circle/blob/main/README.md
- README SHA: 98092073da93e76b5d7695ca3414bdd795180a1a
- Manifests: package.json
- Sampled source files: index.js, lib/modes/CircleMode.js, lib/modes/DirectModeOverride.js, lib/modes/DragCircleMode.js
- Git tree state: captured
- Evidence fingerprint: 310e16100b6df163f941b1bb92a1a2a06a5e1f5d532c7cb36fc3358c9adc7106

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
