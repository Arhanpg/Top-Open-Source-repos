# google/Kotlin-FirViewer

- Company: Alphabet (Google)
- GitHub account: [google](https://github.com/google)
- Repository: https://github.com/google/Kotlin-FirViewer
- Default branch inspected: main
- Repository ID: 336363036
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary package/build manifests and selected implementation files inspected; no build, test, runtime, provider API call, deployment, benchmark or security run executed.
- Confidence: high for documented purpose/features; medium for dependency/runtime categorization.

## Project purpose

Kotlin FIR Viewer is an IntelliJ Platform plugin for inspecting Kotlin's Frontend Intermediate Representation (FIR), Kotlin PSI structures and FIR control-flow graphs for the currently opened source file.

## Why this project is used

Kotlin compiler and IDE developers use it to explore compiler frontend structures and control flow while working in FIR mode, helping them understand how a Kotlin file is represented and analyzed by the IDE/compiler pipeline.

## Core features

- **FIR structure tree:** The FIR Viewer tool window builds and displays a tree of FIR elements for the currently selected Kotlin source file.
- **Kotlin PSI / frontend API view:** The KT Viewer tool window exposes the current file's Kotlin PSI structure and selected information from the newer IntelliJ frontend API.
- **Control-flow graph view:** The CFG Viewer derives FIR control-flow graph text using the Kotlin FIR graph visitor and renders it as SVG through Graphviz `dot`.
- **IDE tool-window integration:** The plugin registers FIR Viewer, KT Viewer and CFG Viewer panels in IntelliJ and refreshes the selected file when editor tabs change.
- **Graph rendering and caching:** CFG rendering is performed asynchronously, cached by virtual file and stored in a temporary FIR Viewer render directory.
- **Gradle IntelliJ plugin build:** The Gradle build creates an IntelliJ plugin distribution under `build/distributions`.

## Technology stack

- Languages: Kotlin, Gradle build DSL
- Frameworks/libraries: IntelliJ Platform Plugin SDK; Kotlin FIR / Analysis API; Kotlin PSI
- Dependencies: kotlin-stdlib, kotlin-reflect, svg-salamander 1.0, Google Guava cache (used in source), JUnit Jupiter 5.6.0
- Build/package tools: Gradle; org.jetbrains.intellij Gradle plugin 1.5.3; Kotlin JVM Gradle plugin 1.7.255-SNAPSHOT
- Runtimes: JVM target 11; IntelliJ IDEA 2021.2 plugin target configured in build.gradle
- Databases/storage: Not established / not applicable
- Infrastructure: Not established
- Platforms: IntelliJ IDEA with Kotlin plugin in FIR mode; Graphviz `dot` executable required for CFG rendering

## Setup and usage

- The README says the plugin only works when the installed Kotlin IDE plugin is running in FIR mode; install a release ZIP through IntelliJ's Plugins settings.
- For local development, build the Kotlin IDE plugin and `kotlin.fir` artifact from a matching Kotlin compiler checkout, install required Kotlin dependencies to the local Maven repository, and place the resulting `kotlin.fir.jar` in the FirViewer project root.
- Run `./gradlew buildPlugin`; the plugin ZIP is produced under `build/distributions`.
- Install Graphviz so the `dot` executable is available on PATH to render CFG graphs as SVG.
- README and Gradle build file plus FIR/CFG tool-window implementation files were inspected; no build or IDE runtime test was performed.

## Limitations and caveats

- The plugin is tightly coupled to an unreleased/particular Kotlin FIR plugin/compiler build; the README warns that compiler versions must match the local Kotlin IDE plugin build.
- The plugin is not a generic Kotlin source browser: it requires Kotlin plugin FIR mode.
- CFG visualization requires Graphviz `dot` to be installed and accessible through PATH.
- No IntelliJ launch, plugin installation, Gradle build or FIR graph rendering was executed.

## Evidence and provenance

- Upstream README: https://github.com/google/Kotlin-FirViewer/blob/main/README.md
- README blob SHA recorded in catalogue evidence: `8fc3f2661bff1f5725e1d662919728872a620c72`
- Manifest(s) inspected: build.gradle
- Selected implementation files inspected: src/main/kotlin/io/github/tgeng/firviewer/CfgRenderService.kt, FirViewerToolWindowFactory.kt
- Company/account mapping: verified in `config/company_accounts.csv`; where the upstream project itself identifies a different foundation/maintainer context, that distinction is stated above.
- This is a manual documentation/manifest and selected-source review, not an exhaustive code, build, test, security or performance audit.
