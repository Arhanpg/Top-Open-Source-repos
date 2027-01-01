# google/csp-evaluator

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/csp-evaluator
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:37:12+00:00

## Project purpose

--------------------------------------------------------------------------------

## Why this project is used

--------------------------------------------------------------------------------

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/jasmine, jasmine, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: allowlist_bypasses/angular.ts, allowlist_bypasses/flash.ts, allowlist_bypasses/jsonp.ts, checks/checker.ts

## Setup and usage

- Example Usage: import {CspEvaluator} from "csp_evaluator/dist/evaluator.js";
- Example Usage: import {CspParser} from "csp_evaluator/dist/parser.js";
- Example Usage: const parsed = new CspParser("script-src https://google.com").csp;
- Example Usage: console.log(new CspEvaluator(parsed).evaluate());

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/csp-evaluator/blob/master/README.md
- README SHA: dcfe196fc736a9009b40713690b98cf67acbfd32
- Manifests: package.json
- Sampled source files: allowlist_bypasses/angular.ts, allowlist_bypasses/flash.ts, allowlist_bypasses/jsonp.ts, checks/checker.ts
- Git tree state: captured
- Evidence fingerprint: 02193eff195f13522a79451b7547d7f9f74141c6c425ad369c9fc8432a093647

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
