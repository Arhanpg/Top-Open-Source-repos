# google/closure-stylesheets

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/closure-stylesheets
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T23:58:36+00:00

## Project purpose

This project is officially end-of-life. Users are welcome to maintain it in a fork, but there will be no more Google-authored changes published. While Closure Stylesheets was ahead of its time when it was first released in 2011, it has since been outpaced by much more active projects with wider community support. Even within Google, we're working on moving all CSS compilation infrastructure to a combination of [Sass] and [PostCSS] plugins, including [Autoprefixer], [RTLCSS], [cssnano], [postcss-rename], [Stylelint], and a few internal plugins that we hope to one day share with the world. [Custom properties] and [calc()] are excellent standard CSS options that are widely supported in modern browsers.

## Why this project is used

A CSS+ transpiler that lints, optimizes, and I18n-izes

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: args4j, closure-compiler-unshaded, closure-stylesheets, gson, guava, javacc, jsr305, junit, maven-assembly-plugin, maven-compiler-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-source-plugin, mockito-core, ph-javacc-maven-plugin, truth
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/com/google/common/css/AbstractCommandLineCompiler.java, src/com/google/common/css/compiler/ast/AbstractGssParser.java, src/com/google/common/css/compiler/ast/AccessibleErrorManager.java, src/com/google/common/css/compiler/ast/AtRuleHandler.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/closure-stylesheets/blob/master/README.md
- README SHA: 5bd940387ab4d470d553e7b2fe6477602d3fc66e
- Manifests: pom.xml
- Sampled source files: src/com/google/common/css/AbstractCommandLineCompiler.java, src/com/google/common/css/compiler/ast/AbstractGssParser.java, src/com/google/common/css/compiler/ast/AccessibleErrorManager.java, src/com/google/common/css/compiler/ast/AtRuleHandler.java
- Git tree state: captured
- Evidence fingerprint: 76833cb39b07ea43e347c000da07e2b68f32cb52020840dc695e85f094663e69

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
