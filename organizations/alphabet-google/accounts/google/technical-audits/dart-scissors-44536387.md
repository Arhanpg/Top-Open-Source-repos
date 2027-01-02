# google/dart-scissors

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/dart-scissors
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:41:36+00:00

## Project purpose

**Smarter resources for Angular apps: CSS pruning, bidirectional layouts, SVG & PNG optimization, Sass compilation, locale permutations, automatic reload.**

## Why this project is used

sCiSSors: smarter resources for Angular(1,2) apps: CSS pruner & bidirectionalizer, Sass runner, image optimizer, locale permutations

## Core features

- CSS pruning for Angular (see example/angular1, example/angular2):: CSS pruning for Angular (see example/angular1, example/angular2):
  - Evidence: README.md#Features
- Finds which .css rules are not used by Angular templates and removes them.: Finds which .css rules are not used by Angular templates and removes them.
  - Evidence: README.md#Features
- Supports ng-class and class with programmatic interpolated fragments: Supports ng-class and class with programmatic interpolated fragments
  - Evidence: README.md#Features
- Disabled by default in debug mode.: Disabled by default in debug mode.
  - Evidence: README.md#Features
- CSS mirroring / bidirectionalization that works with Angular2's transformer:: CSS mirroring / bidirectionalization that works with Angular2's transformer:
  - Evidence: README.md#Features
- Uses CSSJanus to produce a single CSS file that supports both RTL & LTR layouts!: Uses CSSJanus to produce a single CSS file that supports both RTL & LTR layouts!
  - Evidence: README.md#Features
- Given foo { color: blue; float: left }, it generates:: Given foo { color: blue; float: left }, it generates:
  - Evidence: README.md#Features
- Sass compilation:: Sass compilation:
  - Evidence: README.md#Features
- Compiles *.sass and *.scss files with sassc,: Compiles *.sass and *.scss files with sassc,
  - Evidence: README.md#Features
- Rebuilds .css files whenever their .sass sources are modified.: Rebuilds .css files whenever their .sass sources are modified.
  - Evidence: README.md#Features
- Image inlining:: Image inlining:
  - Evidence: README.md#Features
- Expands inline-image: Expands inline-image
  - Evidence: README.md#Features
- By default in debug mode, links to images instead of inlining them.: By default in debug mode, links to images instead of inlining them.
  - Evidence: README.md#Features
- PNG optimization:: PNG optimization:
  - Evidence: README.md#Features
- Calls pngcrush to remove all metadata that is useless for rendering.: Calls pngcrush to remove all metadata that is useless for rendering.
  - Evidence: README.md#Features

## Technology stack

- Languages: Dart, Python, CSS, Shell, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/install_dependencies.sh, scripts/presubmit.sh, scripts/publish.sh, scripts/serve.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: - Assumes if foo.html exists, foo.css is only used from there (conventions
- Limitations: matter). This means sCiSSors should be disabled or used with caution when
- Limitations: using Angular2 with ViewEncapsulation.None (see section below).
- Limitations: - Very limited support of CSS rules (naive and hopefully pessimistic matching),
- Limitations: - Bails out of pruning as soon as it doesn't recognize the (map literal)
- Limitations: syntax of an ng-class (or if the map has non-string-literal keys),
- Limitations: - Does not detect direct / handle DOM manipulations done in .dart companion
- Limitations: files yet (html:Element.classes, etc).

## Evidence and provenance

- README: https://github.com/google/dart-scissors/blob/master/README.md
- README SHA: 381115ffcd924adfa1f01eb8c15b7c679ad566c9
- Manifests: none
- Sampled source files: scripts/install_dependencies.sh, scripts/presubmit.sh, scripts/publish.sh, scripts/serve.py
- Git tree state: captured
- Evidence fingerprint: 11d3fef1e9fd37443b1a14ec3d78d8fc3e20a5e31f48366dd477106894ac7770

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
