# microsoft/BuildUpToDateChecker

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/BuildUpToDateChecker
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:01:11+00:00

## Project purpose

The BuildUpToDateChecker is a tool that will help catch common incremental build problems. The tool will run against an MSBuild project (or project tree) and analyze it. Currently, it looks for five common issues: 1. Items with CopyToOutputDirectory set to 'Always'. 2. Items with CopyToOutputDirectory set to 'PreserveNewest' where the source file is newer (based on file timestamp) than the copied output file. 3. Reference items that are newer than the generated CopyUpToDateMarker (*.copycomplete) file. 4. Any input files that are newer than the newest output file. 5. Any output files that do not exist.

## Why this project is used

Performs a fast check of MSBuild projects to see if they are up to date or if they require a rebuild. This helps locate overbuilding scenarios.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/BuildChecks/BuildCheckProvider.cs, src/BuildChecks/CheckAlwaysCopyToOutput.cs, src/BuildChecks/CheckAreCopyToOutputDirectoryFilesValid.cs, src/BuildChecks/CheckCopyUpToDateMarkersValid.cs

## Setup and usage

- Usage: NOTE: The BuildUpToDateChecker tool uses a feature (project graph generation) requiring MSBuild 16.4 which is currently in preview. You can download this preview here. If you have multiple installations (or aren't using a Visual Studio Command Prompt), be sure to use the --msbuild argument to point to this version.
- Usage: In order for the BuildUpToDateChecker tool to be accurate, the first step is to do a full build with MSBuild:
- Usage: msbuild my_root_project.proj
- Usage: Once built, use this tool as follows:
- Usage: .\BuildUpToDateChecker.exe my_root_project.proj
- Usage: Output will be generated to the console.
- Usage: Project results will (by default) be output to file ".\project-results.json".

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/BuildUpToDateChecker/blob/master/README.md
- README SHA: 3c98de4dd082dfe27c20cbc5989afc9107e8a79c
- Manifests: none
- Sampled source files: src/BuildChecks/BuildCheckProvider.cs, src/BuildChecks/CheckAlwaysCopyToOutput.cs, src/BuildChecks/CheckAreCopyToOutputDirectoryFilesValid.cs, src/BuildChecks/CheckCopyUpToDateMarkersValid.cs
- Git tree state: captured
- Evidence fingerprint: 361e467d3e241b63b84884de875476f365aeb4e18cb36f113fa2eec6cffd89af

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
