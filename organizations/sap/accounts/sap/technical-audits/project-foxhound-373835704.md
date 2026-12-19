# SAP/project-foxhound

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/project-foxhound
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:56:35+00:00

## Project purpose

This is the repository for project "Foxhound", a Firefox fork capable of tracking taint flows through the browser.

## Why this project is used

A web browser with dynamic data-flow tracking enabled in the Javascript engine and DOM, based on Mozilla Firefox (https://github.com/mozilla-firefox/firefox). It can be used to identify insecure data flows or data privacy leaks in client-side web applications.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, C++, HTML, C, Kotlin, Python, Rust, TypeScript, Assembly, Fluent, CSS, Java, Makefile, Objective-C++, Shell, WebIDL, GLSL, NSIS, SCSS, Objective-C, Perl, Roff, Pawn, M4, CMake, C#, NASL, Jinja, Swift, Dockerfile, Starlark, IL Assembly, Meson, PHP, Ragel, HLSL, WGSL, Batchfile, XSLT, Go, AIDL, Lex, Go Template, Pascal, Befunge, GDB, PowerShell, SWIG, IDL, Yacc, RenderScript, Awk, Euphoria, sed, DTrace, R, Mako, Ruby, Gnuplot, CoffeeScript, WebAssembly, Scilab, Linker Script, Stylus
- Frameworks/libraries: Unknown / not established
- Dependency names: allocator-api2, arrayvec, bindgen, bitflags, byteorder, bytes, cc, chrono, clap, crossbeam-utils, dirs, dist-bin, env_logger, flate2, fluent, fluent-langneg, fnv, form_urlencoded, futures, futures-channel, futures-core, futures-executor, futures-sink, futures-util, getrandom, hashbrown, hex, hyper, icu_locale_core, icu_properties, idna, indexmap, itertools, libc, log, memchr, mio, mozbuild, mozilla-central-workspace-hack, nom, num-integer, num-traits, object, once_cell, percent-encoding, phf, proc-macro2, quote, regex, rkv, scroll, semver, serde, serde_json, smallvec, stable_deref_trait, strsim, syn, tempfile, time, time-macros, tinystr, tokio, tokio-util, toml, tracing, unic-langid, unic-langid-impl, unicode-bidi, uniffi, url, uuid, xml-rs, yoke, zerocopy, zerofrom, zerovec, zip
- Build/package tools: Gradle build file, Cargo manifest, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: browser/app/desktop-launcher/main.cpp, browser/app/nmhproxy/src/main.rs, browser/components/shell/rust/shell_windows/src/lib.rs, devtools/client/aboutdebugging/src/actions/index.js

## Setup and usage

- Usage: If an insecure data flow is discovered by the browser, it will output a warning message to the JavaScript console and trigger the __taintreport event.
- Usage: To get more information about the discovered data flow, you can add an event listener like this:
- Usage: function handleTaintReport(report) {
- Usage: console.log(report.detail);
- Usage: window.addEventListener("__taintreport", handleTaintReport);
- Usage: This functionality can be expanded in a web extension in order to alert the user or to export findings for reporting.
- Usage: More information on the sources and sinks which are instrumented as part of the code can be found here.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/project-foxhound/blob/main/README.md
- README SHA: 2803b16291802de7109b01ec35a7b4e7bdc94c81
- Manifests: build.gradle, Cargo.toml, dockerfiles/Dockerfile, build/workspace-hack/Cargo.toml, config/mozunit/setup.py, browser/app/nmhproxy/Cargo.toml
- Sampled source files: browser/app/desktop-launcher/main.cpp, browser/app/nmhproxy/src/main.rs, browser/components/shell/rust/shell_windows/src/lib.rs, devtools/client/aboutdebugging/src/actions/index.js
- Git tree state: captured
- Evidence fingerprint: 24199e08d527104c60079360f4d0ec0b50271204f712048f988dcd0addc83b7d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
