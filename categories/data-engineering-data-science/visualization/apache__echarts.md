---
repository: apache/echarts
url: https://github.com/apache/echarts
category: data-engineering-data-science
subcategory: visualization
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, package.json, Apache LICENSE and build/test scripts inspected
---

# apache/echarts

**GitHub:** [https://github.com/apache/echarts](https://github.com/apache/echarts)  
**Category:** Data engineering and data science / JavaScript data visualization  
**Default branch:** `master`  
**Audit status:** Manual static review of the charting library, npm package metadata, render/build configuration and license. No chart bundle, SSR render or browser visual test was run.

## Technology stack

- **Language:** JavaScript/TypeScript with TypeScript declaration output.
- **Rendering layer:** Apache ECharts is built on `zrender`, a lightweight rendering library; package metadata declares `zrender` 6.1.0.
- **Distribution:** npm package `echarts`, version 6.1.0 in the inspected manifest.
- **Rendering modes:** Canvas and SVG are listed in the package keywords/README ecosystem.
- **Build/test:** Node.js build scripts, Jest unit tests, visual tests, TypeScript checks and ESLint.
- **License:** Apache-2.0.

## Core features

- Provides interactive, customizable charts and data visualizations for browser applications.
- Offers chart configuration through a declarative options object and supports dynamic data updates.
- Supports a broad collection of visualization types, from standard charts to specialized and geospatial visualizations.
- Provides browser and CDN distribution through npm and prebuilt bundles.
- Includes extension, theme, localization, server-side rendering and visual-test infrastructure in the repository.
- Supports both lightweight Canvas/SVG-based rendering paths through the underlying renderer.

## Why and how it is useful

Apache ECharts is useful for dashboards, analytics interfaces and data-rich web applications that need interactive visualizations without building chart rendering from scratch. It provides a broad chart catalogue and a customizable option model, while keeping rendering and chart logic in a reusable JavaScript library.

## Evidence and verification status

- [Upstream README](https://github.com/apache/echarts/blob/master/README.md)
- [npm package manifest](https://github.com/apache/echarts/blob/master/package.json)
- [LICENSE](https://github.com/apache/echarts/blob/master/LICENSE)
- [Official handbook](https://echarts.apache.org/handbook/en/get-started/)
- Verified: package name/version, dependency on zrender, README functionality, build/test scripts and Apache-2.0 license.
- **Version caveat:** The inspected package manifest declares ECharts 6.1.0 and zrender 6.1.0. Use the package's release-specific docs and avoid mixing source files with artifacts from a different major version.
- **Rendering caveat:** Canvas/SVG rendering and server-side rendering have different browser/runtime requirements. Validate the selected renderer and SSR path in the target application.
- Not verified: browser compatibility, chart accessibility, visual fidelity, large-data performance, SSR correctness or production deployment.
