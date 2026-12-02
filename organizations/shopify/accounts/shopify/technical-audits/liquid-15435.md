# Shopify/liquid

- Company: Shopify (catalogue company association; configured GitHub-account mapping remains unverified)
- GitHub account: [Shopify](https://github.com/Shopify)
- Repository: https://github.com/Shopify/liquid
- Default branch inspected: main
- Repository ID: 15435
- Audit status: manual_reviewed
- Manual review scope: README and liquid.gemspec inspected; source implementation not reviewed; no gem installation or tests executed.
- Confidence: medium

## Project purpose

Liquid is a Ruby template engine designed to let users edit application presentation safely without allowing arbitrary code execution in templates.

## Why this project is used

It is useful when an application needs user-editable templates, such as HTML or email content, while keeping template execution constrained and separating compilation from rendering.

## Core features

- **Non-evaluating template model:** The README explicitly states that Liquid templates are designed not to evaluate arbitrary user-written code.
- **Separate parse/compile and render stages:** Templates can be parsed/compiled separately and later rendered using a hash of local variables and objects.
- **Tags, filters and environments:** The README describes scoped environments that encapsulate custom tags, filters and configuration.
- **HTML and email templating:** The README identifies HTML and email rendering as intended use cases and provides a product-list template example.
- **Resource and error controls:** The README includes dedicated sections for error modes, undefined variables/filters and resource limits.

## Technology stack

- Language/runtime: Ruby; liquid.gemspec requires Ruby >= 3.0.0.
- Package: RubyGem named `liquid`; README documents installation via a Gemfile entry.
- Dependencies: runtime dependencies in the inspected gemspec include strscan >= 3.1.1 and bigdecimal.
- Development tools: Rake (~>13.0) and Minitest are listed as development dependencies.
- Build/package: RubyGems gemspec; runtime rendering does not require a separate web framework.

## Setup and usage

- README documents adding `gem 'liquid'` to a Gemfile.
- The usage example calls `Liquid::Template.parse(...)` and renders with a local-variable hash.

## Limitations and caveats

- Liquid is a template engine, not a full application framework or database layer.
- The safety model described in README is a design goal; the implementation was not subjected to a security assessment in this review.
- No package installation or test suite was executed.

## Evidence and provenance

- Upstream README: https://github.com/Shopify/liquid/blob/main/README.md
- Build/dependency manifest: https://github.com/Shopify/liquid/blob/main/liquid.gemspec
- Repository owner/name and default branch cross-checked against GitHub repository search results.
- This dossier records maintainer-documented capabilities. No source build, runtime execution, test suite, deployment, benchmark or security scan was performed.

## Company attribution note

The repository is published under the GitHub account shown above. The catalogue's company-account mapping CSV currently marks this account mapping as unverified; the dossier therefore preserves that caveat instead of presenting the corporate relationship as independently verified.
