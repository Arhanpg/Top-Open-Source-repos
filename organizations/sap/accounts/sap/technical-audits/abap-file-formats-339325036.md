# SAP/abap-file-formats

- Catalogue company: SAP
- GitHub account: [SAP](https://github.com/SAP)
- Repository: https://github.com/SAP/abap-file-formats
- Default branch inspected: main
- Repository ID: 339325036
- License / content licence: MIT
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary manifests and selected implementation/documentation files inspected; no builds, tests, application runs, cloud calls, cluster deployments or host changes executed.
- Confidence: high for documented purpose/features; medium for compatibility and stack interpretation.

## Project purpose

SAP ABAP File Formats defines human-readable file representations for ABAP repository objects and supplies JSON schemas, interface type definitions and examples for supported ABAP object types. The goal is a complete, transparent representation that can be shared between developer tools.

## Why this project is used

ABAP tooling authors and developers use the format definitions to exchange repository objects as files, enabling version control, code review, tool interoperability and integration with workflows such as ADT, gCTS and community tools such as abapGit.

## Core features

- **Object-specific file format catalog:** Each supported ABAP object type has a dedicated folder with a format README, a JSON schema/version file, ABAP interface/type representation and example object files.
- **Standardized filenames:** The specification defines a filename pattern containing object name, object type, optional sub-object/content type and language, with namespaces represented in a portable form.
- **Multiple ABAP content extensions:** The documented representations cover `.abap`, `.abdl`, `.acds`, `.csn`, `.ddic`, `.json`, `.properties` and `.xdp` file types.
- **Metadata separation:** Each repository object includes a metadata JSON file for non-redundant values such as description text, original language and ABAP language version, while excluding system-specific dates/user/editor metadata.
- **JSON Schema definitions:** Versioned schema files define the structure of each object format; example files and ABAP interface types illustrate the serialized representation.
- **Generated schema tooling:** The `generate` package clones the companion `abap-file-formats-tools` repository, copies ABAP type/dependency sources and transpiles ABAP before generating JSON schemas.
- **Compatibility checks:** The `compatibility-check` package includes schema-diff tooling to validate changes and identify compatibility implications across format versions.
- **Repository format conventions:** The technical specification requires UTF-8 without BOM, LF line endings, final newline and two-space JSON indentation; `.editorconfig` reflects the formatting rules.

## Technology stack

- Languages: ABAP, JSON Schema, JavaScript (ES modules), Python (validation/scripts)
- Frameworks/libraries: ABAP file-format specification; JSON Schema validation; @abaplint transpiler/runtime
- Dependencies: @abaplint/database-sqlite, @abaplint/runtime, @abaplint/transpiler-cli, @actions/core, json-schema-diff
- Build/package tools: Node.js and npm scripts; ABAP transpilation helper from companion repository `SAP/abap-file-formats-tools`; JSON Schema generation via `generate/aff.mjs`; EditorConfig and JSON schema compatibility checks
- Runtimes: Node.js for generation/compatibility tooling; ABAP development environment for consuming/generating ABAP type definitions
- Databases/storage: SQLite-backed @abaplint database dependency used by the transpiler toolchain; not the file format itself
- Infrastructure: 
- Platforms: ABAP development systems/tools such as ADT and gCTS; JSON/file-based interchange and version-control environments

## Setup and usage

- Use the `file-formats/` directory to find the folder corresponding to the ABAP object type and read that format's README, versioned JSON schema, ABAP interface definition and example files.
- Follow `docs/specification.md` for filename composition, file extensions, namespace normalization, metadata JSON, language tags and formatting requirements.
- For schema generation, the `generate` package's npm scripts clone `SAP/abap-file-formats-tools`, copy dependencies/type sources and run the ABAP transpilation pipeline before invoking `generate/aff.mjs`.
- The `compatibility-check` package provides JSON Schema diff/compatibility tooling; inspect its package scripts before changing published format definitions.
- The README explicitly says the formats are still in an early phase and may change incompatibly without a new format version; SAP does not recommend them for productive use yet.
- README, technical specification, JSON schema/object-type tree, generate/package.json, compatibility-check/package.json and the generation script were inspected; no schema generation, validation or downstream ABAP tooling import was executed.

## Limitations and caveats

- The README explicitly warns that the file formats are early-stage, may change incompatibly and are not recommended for productive use yet.
- Not every ABAP repository object is necessarily represented; coverage depends on the object-type folders and schemas present in the current repository revision.
- The generated schemas depend on a separate companion tools repository and ABAP-to-JavaScript transpilation pipeline; a missing or incompatible companion-tool revision can affect generation.
- A JSON schema validation pass does not, by itself, prove that a serialized object can be imported into every ABAP system/version or that ADT, gCTS and abapGit all support the same object coverage.
- No schema generation, format validation, ABAP serialization/deserialization or productive ABAP import was run.

## Evidence and provenance

- Upstream README: https://github.com/SAP/abap-file-formats/blob/main/README.md
- README blob SHA recorded in catalogue evidence: `1c931cafad21102dacfee9b27c874388d7ef02e7`
- Build/package metadata inspected: generate/package.json, compatibility-check/package.json, .editorconfig, docs/specification.md
- Selected source/documentation files inspected: README.md, docs/specification.md, docs/json.md, file-formats/*/README.md, file-formats/*/*-v1.json, generate/package.json, generate/aff.mjs, compatibility-check/package.json, .editorconfig
- Company/account mapping: verified in `config/company_accounts.csv`; special licensing and authorship caveats are described above.
- This is a manual README/manifest/selected-source review, not an exhaustive source-code, build, test, security, deployment or performance audit.
