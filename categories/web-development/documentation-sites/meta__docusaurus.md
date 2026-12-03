---
repository: meta/docusaurus
url: https://github.com/meta/docusaurus
category: web-development
subcategory: documentation-sites
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, root package manifest, packages/docusaurus/package.json, .nvmrc and documentation license notice inspected
---

# meta/docusaurus

**GitHub:** [https://github.com/meta/docusaurus](https://github.com/meta/docusaurus)  
**Category:** Web development / documentation site generator  
**Default branch:** main  
**Audit status:** Manual static review of the TypeScript/React monorepo, Docusaurus core package, build requirements and license separation. No documentation site was generated or deployed.

## Technology stack

- **Language/runtime:** TypeScript and JavaScript; Node.js 26 is specified in the inspected .nvmrc.
- **Core package:** @docusaurus/core 4.0.0 in the inspected package manifest.
- **Frontend/rendering:** React, MDX, CSS, static-site generation and server-side rendering.
- **Build tooling:** pnpm workspaces with a modular package architecture; the core package uses TypeScript and Rspack-related bundler dependencies.
- **Extension model:** Themes, plugins, presets, Markdown/MDX processing, localization and search integration.
- **License:** MIT for the Docusaurus source code. Documentation content and some site assets may have separate notices; review the documentation license before reusing website content.

## Core features

- Generates documentation websites from Markdown and MDX.
- Provides versioned documentation, navigation/sidebar generation and multiple language/localization support.
- Supports React components inside documentation pages.
- Includes plugin, theme and preset extension points.
- Offers search integration, static assets, code highlighting and customizable themes.
- Supports static hosting and server-side rendering workflows.

## Why and how it is useful

Docusaurus is useful for building maintainable documentation portals for SDKs, libraries, APIs, developer platforms and open-source projects. It turns Markdown/MDX content into a navigable website while allowing teams to customize the site with React components and plugins.

## Evidence and verification status

- [Upstream README](https://github.com/meta/docusaurus/blob/main/README.md)
- [Root package manifest](https://github.com/meta/docusaurus/blob/main/package.json)
- [Docusaurus core package manifest](https://github.com/meta/docusaurus/blob/main/packages/docusaurus/package.json)
- [Node version file](https://github.com/meta/docusaurus/blob/main/.nvmrc)
- [LICENSE](https://github.com/meta/docusaurus/blob/main/LICENSE)
- Verified: core package version 4.0.0, Node 26 toolchain declaration, TypeScript/React/MDX architecture and MIT source-code license.
- **Version caveat:** Docusaurus 4.0.0 is the inspected core package version. Match the CLI, plugins, themes and Node toolchain to the same major release.
- **Content-license caveat:** Software license and documentation/content license can differ. Check the documentation repository's content notice before copying prose, images or other assets into another site.
- **Build caveat:** The repository is a large monorepo; consuming projects generally use the published Docusaurus packages rather than building the entire repository.
- Not verified: generated site compatibility, plugin ecosystem behavior, search indexing, i18n completeness, accessibility or production deployment.
