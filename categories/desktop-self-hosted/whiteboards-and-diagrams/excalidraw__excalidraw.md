---
repository: excalidraw/excalidraw
url: https://github.com/excalidraw/excalidraw
category: desktop-self-hosted
subcategory: whiteboards-and-diagrams
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, monorepo package.json, @excalidraw/excalidraw package manifest and MIT LICENSE inspected
---

# excalidraw/excalidraw

**GitHub:** [https://github.com/excalidraw/excalidraw](https://github.com/excalidraw/excalidraw)  
**Category:** Desktop and self-hosted software / collaborative whiteboard and diagram editor  
**Default branch:** `master`  
**Audit status:** Manual static review of the editor/library, React package metadata, build tooling and license. No editor deployment, collaboration session or embedded application was run.

## Technology stack

- **Frontend:** React 19 and TypeScript.
- **Monorepo/build:** pnpm workspace; inspected root manifest requires Node.js 22.13+ and pnpm 11+.
- **Published SDK:** npm package `@excalidraw/excalidraw`, version 0.18.0 in the inspected package manifest.
- **Application:** Excalidraw editor app plus reusable React component package and supporting common/element/history/math packages.
- **Collaboration:** README describes real-time collaborative editing with end-to-end encryption in the hosted editor.
- **License:** MIT.

## Core features

- Provides an infinite canvas with a hand-drawn visual style for diagrams, sketches and wireframes.
- Includes shapes, arrows, text, free-draw, sticky notes, frames, embeds, laser pointer and eraser tools.
- Supports keyboard-driven flowchart creation, Mermaid import/conversion and chart generation from spreadsheet data.
- Exports drawings to PNG, SVG and clipboard, and saves editable `.excalidraw` JSON files.
- Supports reusable shape libraries and can be embedded into React applications using `@excalidraw/excalidraw`.
- Hosted editor supports real-time collaboration and end-to-end encryption according to the README.

## Why and how it is useful

Excalidraw is useful for quick architecture sketches, flowcharts, wireframes, teaching diagrams and collaborative whiteboarding. The reusable React package also makes it possible to embed the editor in an application rather than requiring users to open a separate whiteboard site.

## Evidence and verification status

- [Upstream README](https://github.com/excalidraw/excalidraw/blob/master/README.md)
- [Monorepo package manifest](https://github.com/excalidraw/excalidraw/blob/master/package.json)
- [Published React package manifest](https://github.com/excalidraw/excalidraw/blob/master/packages/excalidraw/package.json)
- [MIT LICENSE](https://github.com/excalidraw/excalidraw/blob/master/LICENSE)
- Verified: React/TypeScript and Node/pnpm requirements, npm package name/version, canvas/export features and MIT license.
- **Component boundary:** The repository contains the editor app and a reusable React package. The npm package is an embeddable component, not a server-side whiteboard service by itself.
- **Collaboration boundary:** The README's end-to-end encrypted collaboration description refers to the editor's collaboration service; self-hosting the static React package alone does not automatically deploy that service.
- Not verified: end-to-end encryption implementation, multi-user concurrency, accessibility, exports, app deployment or runtime performance.
