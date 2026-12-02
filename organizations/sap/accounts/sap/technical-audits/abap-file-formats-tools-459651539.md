# SAP/abap-file-formats-tools

- Catalogue company: SAP
- GitHub account: [SAP](https://github.com/SAP)
- Repository: https://github.com/SAP/abap-file-formats-tools
- Default branch inspected: main
- Repository ID: 459651539
- License: MIT
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/package configuration and selected implementation/documentation files inspected; no build, tests, deployment, device integration or model runtime executed.
- Confidence: high for documented features/source changes; medium for stack/target compatibility.

## Project purpose

SAP ABAP File Formats Tools is the companion ABAP toolset for the SAP ABAP File Formats specification. It contains ABAP programs and classes for generating JSON Schemas, XSLT transformations and repository-format files from ABAP interface/type definitions.

## Why this project is used

ABAP platform developers and maintainers use the tools to derive machine-readable schemas and serialized repository artifacts from ABAP type metadata, helping maintain the file-format definitions and supporting code exchange between ABAP development systems and external tools.

## Core features

- **JSON Schema generation:** `z_generate_json_schema` accepts an ABAP interface and type name, resolves the runtime type description and calls the AFF schema generator to produce a JSON Schema with a versioned schema ID.
- **XSLT generation:** The same report exposes an XSLT option and delegates output generation to the AFF generator/writer infrastructure.
- **Repository-format generation:** `z_generate_repo` lets a developer select an ABAP object type, interface/type/example and generate repository-format output to the console or a ZIP/file destination.
- **ABAP type reflection:** The generator uses `cl_abap_typedescr`, structure/table/element descriptors and component metadata to traverse ABAP types and generate corresponding output.
- **Schema metadata and validation:** The JSON schema writer adds schema IDs, format-version metadata, field/enum descriptions and constraint annotations derived from ABAP Doc.
- **ABAP Doc annotation parsing:** `zcl_aff_abap_doc_parser` parses annotations such as `$default`, `$values`, `$required`, `$minimum`, `$maximum`, `$minLength`, `$maxLength`, `$pattern` and conditional requirements.
- **Validation and warning logs:** Generator components report issues such as missing mandatory HEADER/FORMAT_VERSION fields, unsupported top-level field structures or type shapes that cannot be processed.
- **JavaScript-transpiled helper tooling:** The package scripts use the ABAP-to-JavaScript transpiler/runtime toolchain to run selected ABAP generator logic and schema checks in Node.js-based development workflows.

## Technology stack

- Languages: ABAP, JavaScript (ES modules for helper scripts), JSON Schema
- Frameworks/libraries: ABAP Runtime Type Services (RTTS); SAP ABAP File Formats generator/writer interfaces; @abaplint/transpiler and runtime ecosystem
- Dependencies: ABAP platform interfaces/classes provided by the target ABAP system, @abaplint/runtime and transpiler-related packages declared in package.json
- Build/package tools: ABAP development/transport tooling; Node.js/npm scripts; @abaplint ABAP transpilation tooling
- Runtimes: SAP ABAP application server for the actual reports/classes; Node.js for the companion package scripts and transpiled helper workflow
- Databases/storage: Not established / not applicable
- Infrastructure: ABAP development system and repository object metadata
- Platforms: SAP ABAP systems; local Node.js environment for selected generation/check scripts

## Setup and usage

- Import the ABAP source objects into an ABAP development system with the required AFF interfaces/classes and repository object metadata.
- Run `z_generate_json_schema`, supply the relevant interface and type name, and select JSON Schema or XSLT output; the program resolves the ABAP runtime type and displays the generated content.
- Run `z_generate_repo` to select an object type/interface/type/example and choose console or disk/ZIP output for the repository representation.
- Annotate ABAP types and fields with ABAP Doc metadata where needed; the schema writer interprets constraints such as default values, enumeration values, ranges, lengths, patterns and conditional requirements.
- Use the package.json scripts to run the transpiled helper workflow where applicable; inspect the companion ABAP file-format specification to understand the expected object/schema conventions.
- README, package.json, z_generate_json_schema.prog.abap, z_generate_repo.prog.abap, zcl_aff_generator.clas.abap, zcl_aff_writer_json_schema.clas.abap and zcl_aff_abap_doc_parser.clas.abap were inspected; no ABAP object import, report execution, schema generation or transpiler build was run.

## Limitations and caveats

- The actual generator reports execute in an ABAP system and require matching AFF framework interfaces/classes and repository objects; the GitHub repository alone is not a turnkey web or desktop application.
- The output JSON Schema/XSLT/repository representation must be reviewed against the companion file-format specification; generation does not guarantee downstream consumer compatibility.
- ABAP runtime reflection and ABAP Doc parsing impose constraints on supported type shapes and metadata; the generator records warnings for missing required fields and unsupported structures.
- The companion ABAP File Formats specification is early-stage and its README warns that formats may change incompatibly and are not yet recommended for production.
- No SAP system import, ABAP syntax check, report execution, schema generation, JSON validation or interoperability test was performed.

## Evidence and provenance

- Upstream README: https://github.com/SAP/abap-file-formats-tools/blob/main/README.md
- README blob SHA recorded in catalogue evidence: `92bcd8045075193beed15b0e56e62364d6a93119`
- Build/package metadata inspected: package.json
- Selected source/documentation files inspected: package.json, src/z_generate_json_schema.prog.abap, src/z_generate_repo.prog.abap, src/zcl_aff_generator.clas.abap, src/zcl_aff_writer_json_schema.clas.abap, src/zcl_aff_abap_doc_parser.clas.abap
- Company/account mapping: verified in `config/company_accounts.csv`; repository-specific status, deprecation and branch caveats are stated above.
- This is a manual documentation/manifest/selected-source review, not an exhaustive source-code, build, test, security, deployment or performance audit.
