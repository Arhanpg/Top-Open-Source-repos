# aws-cloudformation/cloudformation-guard

- Company: Amazon
- Account: aws-cloudformation
- Repository: https://github.com/aws-cloudformation/cloudformation-guard
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T07:44:40+00:00

## Project purpose

**Validate Cloud Environments with Policy-as-Code**

## Why this project is used

Guard offers a policy-as-code domain-specific language (DSL) to write rules and validate JSON- and YAML-formatted data such as CloudFormation Templates, K8s configurations, and Terraform JSON plans/configurations against those rules.

## Core features

- **Clauses:** Provides the foundational underpinning for Guard. They are assertions that evaluate to true or false. You can combine clauses using Conjunctive Nor: **Clauses:** Provides the foundational underpinning for Guard. They are assertions that evaluate to true or false. You can combine clauses using Conjunctive Normal Form. You can use them for direct assertions, as part of filters to select values, or for conditional evaluations. To learn more read Guard: Clauses
  - Evidence: README.md#Features of Guard DSL
- **Context-Aware Evaluations, this binding and Loops:** Automatic binding for context values when traversing hierarchical data with support for implicit looping : **Context-Aware Evaluations, this binding and Loops:** Automatic binding for context values when traversing hierarchical data with support for implicit looping over collections with an easy-to-use syntax. Collections can arise from accessing an array of elements, values for a map along with a filter, or from a query. To learn more read Guard: Context-Aware Evaluations, this and Loops
  - Evidence: README.md#Features of Guard DSL
- **Query & Filtering:** Queries support simple decimal dotted format syntax to access properties in the hierarchical data. Arrays/Collections are accessed using : **Query & Filtering:** Queries support simple decimal dotted format syntax to access properties in the hierarchical data. Arrays/Collections are accessed using [] . Map or Struct’s values can use * for accessing values for all keys. All collections can be further narrowed to target specific instances inside the collection using filtering. To learn more read Guard: Query and Filtering
  - Evidence: README.md#Features of Guard DSL
- **Variables, Projections, and Query Interpolation:** Guard supports single shot assignment to variables using a **let** keyword for assignment. All variable ass: **Variables, Projections, and Query Interpolation:** Guard supports single shot assignment to variables using a **let** keyword for assignment. All variable assignments resulting from a query is a list (result set). One can also assign static literals to variables. Variables are assessed using a prefix **%** and can be used inside the Query for interpolation. To learn more read Guard: Query, Projection and Interpolation
  - Evidence: README.md#Features of Guard DSL
- **Complex Composition**: As stated earlier, clauses can be expressed in Conjunctive Normal Form. Clauses on separates lines are ANDs. Disjunctions are expressed: **Complex Composition**: As stated earlier, clauses can be expressed in Conjunctive Normal Form. Clauses on separates lines are ANDs. Disjunctions are expressed using the or|OR keyword. You can group clauses in a named rule. You can then use named rules in other rules to create more advanced compositions. Furthermore, you can have multiple files containing named rules that together form a category of checks for a specific compliance like “ensure encryption at rest”. To learn more read Guard: Com
  - Evidence: README.md#Features of Guard DSL

## Technology stack

- Languages: Rust, TypeScript, JavaScript, Shell, Python, PowerShell, Dockerfile, C, Makefile, Handlebars
- Frameworks/libraries: Unknown / not established
- Dependency names: @actions/core, @actions/exec, @actions/github, @eslint/eslintrc, @eslint/js, @jest/globals, @stylistic/eslint-plugin, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vercel/ncc, cfn-guard, eslint, eslint-plugin-github, eslint-plugin-jest, eslint-plugin-jsonc, eslint-plugin-prettier, globals, jest, make-coverage-badge, prettier, prettier-eslint, ts-jest, typescript
- Build/package tools: Cargo manifest, Docker build configuration, npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: action/src/index.ts, guard-examples/library/src/main.rs, guard-ffi/src/lib.rs, guard-lambda/src/lib.rs

## Setup and usage

- Cargo-based Installation: Now that you have rust and cargo installed, installation of cfn-guard is easy:
- Cargo-based Installation: $ cargo install cfn-guard
- Cargo-based Installation: Check help to see if it is working.
- Cargo-based Installation: Guard is a general-purpose tool that provides a simple declarative syntax to define
- Cargo-based Installation: policy-as-code as rules to validate against any structured hierarchical data (like JSON/YAML).
- Cargo-based Installation: Rules are composed of clauses expressed using Conjunctive Normal Form
- Cargo-based Installation: (fancy way of saying it is a logical AND of OR clauses). Guard has deep
- Cargo-based Installation: integration with CloudFormation templates for evaluation but is a general tool

## Limitations and caveats

- Description: CloudFormation - EC2 Security Group: Type: "AWS::EC2::SecurityGroup"
- Description: CloudFormation - EC2 Security Group: 4. Run the validate command:
- Description: CloudFormation - EC2 Security Group: cfn-guard validate -r security_groups.guard -i network.yaml -d security_groups_fail.yaml
- Description: CloudFormation - EC2 Security Group: - -r specifies the rule file
- Description: CloudFormation - EC2 Security Group: - -i specifies the input parameter file
- Description: CloudFormation - EC2 Security Group: - -d specifies the data file (template) to be validated

## Evidence and provenance

- README: https://github.com/aws-cloudformation/cloudformation-guard/blob/main/README.md
- README SHA: aa93e08bc8b3f0797d5a3173bcc0d6d7ecf40096
- Manifests: Cargo.toml, Dockerfile, Makefile, pyproject.toml, .devcontainer/Dockerfile, action/package.json
- Sampled source files: action/src/index.ts, guard-examples/library/src/main.rs, guard-ffi/src/lib.rs, guard-lambda/src/lib.rs
- Git tree state: captured
- Evidence fingerprint: a1d10493c20d8fc145f710b3033b755af6f8cf1c4cce0607778ba85de04b285a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
