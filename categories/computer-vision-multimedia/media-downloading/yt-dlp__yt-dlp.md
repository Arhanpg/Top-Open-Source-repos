---
repository: yt-dlp/yt-dlp
url: https://github.com/yt-dlp/yt-dlp
category: computer-vision-multimedia
subcategory: media-downloading
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, supportedsites.md, LICENSE and third-party license inventory inspected
---

# yt-dlp/yt-dlp

**GitHub:** [https://github.com/yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp)  
**Category:** Computer vision and multimedia / audio-video download and extraction  
**Default branch:** `master`  
**Audit status:** Manual static review of the CLI/package metadata, supported-site index and licensing files. No site extractor, download, post-processing or bundled executable was run.

## Technology stack

- **Language/runtime:** Python 3.11+.
- **Packaging:** Hatchling-based Python project `yt-dlp`; CLI, embeddable Python package and bundled executable workflows are documented.
- **Core dependencies:** The base package manifest declares no mandatory runtime dependencies; optional/default extras include requests, websockets, mutagen, Brotli, PyCryptodomex and yt-dlp-ejs.
- **Optional integration:** curl-cffi, SecretStorage and Deno are listed as optional extras in `pyproject.toml`.
- **Media tooling:** FFmpeg/ffprobe and other external utilities are used for selected post-processing and media conversion tasks; the exact requirements depend on the requested operation.
- **License:** Unlicense for yt-dlp itself; bundled third-party executables/components retain their respective licenses.

## Core features

- Command-line audio/video downloader with extractors for a large and changing set of websites.
- Provides format selection, output templates, subtitles, metadata, thumbnails, authentication options, post-processing and network controls.
- Supports plugin development and embedding yt-dlp inside other Python programs.
- Includes a machine-readable/maintained supported-sites list and extensive usage/option documentation.
- Provides release files and platform-specific packaged executables.

## Why and how it is useful

yt-dlp is useful for building media-ingestion workflows, archiving content the user is authorized to access, extracting metadata/subtitles and feeding media into downstream transcription or analysis pipelines. Its CLI and Python APIs make it a reusable component in video-processing automation.

## Evidence and verification status

- [Upstream README](https://github.com/yt-dlp/yt-dlp/blob/master/README.md)
- [Package metadata](https://github.com/yt-dlp/yt-dlp/blob/master/pyproject.toml)
- [Supported sites](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md)
- [Unlicense](https://github.com/yt-dlp/yt-dlp/blob/master/LICENSE)
- [Third-party license inventory](https://github.com/yt-dlp/yt-dlp/blob/master/THIRD_PARTY_LICENSES.txt)
- Verified: Python requirement, package/runtime extras, CLI feature areas, supported-site index, Unlicense and third-party bundled-license notice.
- **Site compatibility caveat:** Extractor availability changes as external websites update their APIs and access controls. A site appearing in the supported-site list does not guarantee every URL or account configuration will work.
- **Legal caveat:** Software licensing does not grant permission to download or redistribute the content a user can access. Users remain responsible for copyright, privacy, site terms and applicable laws; the tool's presence is not authorization to bypass access controls.
- **Bundled executable caveat:** The Unlicense applies to yt-dlp itself. The project separately aggregates licenses for third-party components included in PyInstaller executables.
- Not verified: current extractor success, media download integrity, subtitle quality, FFmpeg behavior, site-specific authentication or production reliability.
