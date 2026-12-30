# awslabs/bucket-explorer

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/bucket-explorer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:49:15+00:00

## Project purpose

*To browse a public S3 dataset, use the original read-only project: awslabs/aws-js-s3-explorer.*

## Why this project is used

*To browse a public S3 dataset, use the original read-only project: awslabs/aws-js-s3-explorer.*

## Core features

- **Browse** a bucket folder-by-folder (delimiter /) or as a flat object list. The flat list shows real objects only: the zero-byte folder placeholders that *Crea: **Browse** a bucket folder-by-folder (delimiter /) or as a flat object list. The flat list shows real objects only: the zero-byte folder placeholders that *Create folder* leaves are hidden (they still appear as folders in folder view, and the object count excludes them).
  - Evidence: README.md#Features
- **Upload** individual files or **whole folders** - drag-and-drop, a file picker, or a dedicated folder picker (directory structure preserved as key prefixes). L: **Upload** individual files or **whole folders** - drag-and-drop, a file picker, or a dedicated folder picker (directory structure preserved as key prefixes). Large files use multipart uploads with per-file progress and cancel. Once files are uploaded you can copy the URL of any single object, copy every uploaded object's URL at once, and copy the s3:// URIs of the folders a folder upload created - all built locally, with no request made.
  - Evidence: README.md#Features
- **Download** selected objects/folders:: **Download** selected objects/folders:
  - Evidence: README.md#Features
- Chromium browsers stream straight to a folder you choose (File System Access API), handling very large files. Paths are **relative to the folder you're browsing: Chromium browsers stream straight to a folder you choose (File System Access API), handling very large files. Paths are **relative to the folder you're browsing**: downloading cat.png from inside photos/2026/ gives you cat.png, and a selected sub-folder keeps its structure below that. The download **fails closed per file**: names that already exist in that folder and hidden files or folders (names starting with a dot) are skipped unless you tick the matching option, unsafe names (.., reserved de
  - Evidence: README.md#Features
- Other browsers (Firefox/Safari) download per-object via pre-signed URLs. The browser can't create folders, so the same relative path is flattened into the filen: Other browsers (Firefox/Safari) download per-object via pre-signed URLs. The browser can't create folders, so the same relative path is flattened into the filename (trip/day1.jpg becomes trip_day1.jpg).
  - Evidence: README.md#Features
- **Open** a single object by clicking its row. Images, PDFs and text files (logs, JSON, CSV, config, source code) open in a new tab; .html, .svg and .xml open as: **Open** a single object by clicking its row. Images, PDFs and text files (logs, JSON, CSV, config, source code) open in a new tab; .html, .svg and .xml open as **source** (view-source), they are not rendering; anything else downloads.
  - Evidence: README.md#Features
- **Delete** objects and folders (expanded and deleted page by page with: **Delete** objects and folders (expanded and deleted page by page with
  - Evidence: README.md#Features
- **Create folders** (zero-byte objects with a trailing slash).: **Create folders** (zero-byte objects with a trailing slash).
  - Evidence: README.md#Features
- **View** a bucket's CORS configuration and bucket policy.: **View** a bucket's CORS configuration and bucket policy.
  - Evidence: README.md#Features
- **Optional session persistence** with a live **expiry countdown** (amber under 30 min, red under 15 min) and a pre-upload warning so a large upload isn't starte: **Optional session persistence** with a live **expiry countdown** (amber under 30 min, red under 15 min) and a pre-upload warning so a large upload isn't started against credentials that will expire mid-transfer.
  - Evidence: README.md#Features
- **Light and dark mode.** The sun/moon button at the top right switches themes; light is the default. The choice is remembered in the browser's localStorage (it': **Light and dark mode.** The sun/moon button at the top right switches themes; light is the default. The choice is remembered in the browser's localStorage (it's the only thing the app stores there, and it survives sign-out).
  - Evidence: README.md#Features

## Technology stack

- Languages: JavaScript, CSS, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-cognito-identity, @aws-sdk/client-iam, @aws-sdk/client-s3, @aws-sdk/client-sts, @aws-sdk/lib-storage, @aws-sdk/s3-request-presigner, @eslint/js, @fortawesome/fontawesome-free, bootstrap, esbuild, eslint, globals, vue
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app/App.js, app/components/AddFolderModal.js, app/components/DownloadModal.js, app/components/InfoModal.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: - No silent refresh of expiring credentials - when a session expires, sign in again.
- Limitations: - Credentials stay in the page's memory until you **sign out** (the door icon
- Limitations: in the toolbar), reload, or close the tab. Nothing is written to disk unless
- Limitations: persist-session is on, and even then only to this tab's sessionStorage.
- Limitations: (The light/dark choice is the one exception: it goes to localStorage, and
- Limitations: it is the only thing stored there.) There is no idle timeout: lock your
- Limitations: screen when you walk away.
- Limitations: - In the default OIDC mode, one IAM role per deployment. In-app multi-role

## Evidence and provenance

- README: https://github.com/awslabs/bucket-explorer/blob/main/README.md
- README SHA: 265034afd0b517560ca7ad0630e359d75d28bcbe
- Manifests: package.json
- Sampled source files: app/App.js, app/components/AddFolderModal.js, app/components/DownloadModal.js, app/components/InfoModal.js
- Git tree state: captured
- Evidence fingerprint: 1fb93d47e1a674365c4c55bf3d221cafc75e3f74e69f455fa324e856576e7b21

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
