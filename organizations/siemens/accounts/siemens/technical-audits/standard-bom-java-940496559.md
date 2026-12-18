# siemens/standard-bom-java

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/standard-bom-java
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:49:16+00:00

## Project purpose

A Java library for creating and consuming documents in standard-bom format. "Standard BOM" is our Siemens-internal SBOM format. Every Standard BOM document is a 100% CycloneDX document, so consumers who do not know about Standard BOM can just treat it as CycloneDX and be happy.

## Why this project is used

A Java library for creating and consuming SBOMs in Standard BOM format

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/siemens/sbom/standardbom/BomEntrySortComparator.java, src/main/java/com/siemens/sbom/standardbom/internal/CustomPropertySorter.java, src/main/java/com/siemens/sbom/standardbom/internal/ExtRefProcessor.java, src/main/java/com/siemens/sbom/standardbom/internal/FileProtocolHandler.java

## Setup and usage

- Usage: The API is described in detail in the
- Usage: Javadoc documentation.
- Usage: Here are some examples:
- Usage: - Read a Standard BOM from an input stream:
- Usage: StandardBom bom = null;
- Usage: try (InputStream is = getClass().getResourceAsStream("standard-bom.json")) {
- Usage: bom = new StandardBomParser().parse(is);
- Usage: - Read a Standard BOM from a file:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/siemens/standard-bom-java/blob/main/README.md
- README SHA: 0aef1f3669fa037d6ad6dc7f1139316809f4e6fb
- Manifests: build.gradle
- Sampled source files: src/main/java/com/siemens/sbom/standardbom/BomEntrySortComparator.java, src/main/java/com/siemens/sbom/standardbom/internal/CustomPropertySorter.java, src/main/java/com/siemens/sbom/standardbom/internal/ExtRefProcessor.java, src/main/java/com/siemens/sbom/standardbom/internal/FileProtocolHandler.java
- Git tree state: captured
- Evidence fingerprint: 27662aec2fda4ce7ed6ca8f0d029d019ca997532261a8d5ec2c757f0e92d12c6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
