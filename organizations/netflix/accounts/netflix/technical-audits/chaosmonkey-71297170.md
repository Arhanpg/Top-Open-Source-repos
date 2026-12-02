# Netflix/chaosmonkey

- Company: Netflix (catalogue company association; configured GitHub-account mapping remains unverified)
- GitHub account: [Netflix](https://github.com/Netflix)
- Repository: https://github.com/Netflix/chaosmonkey
- Default branch inspected: master
- Repository ID: 71297170
- Audit status: manual_reviewed
- Manual review scope: README and go.mod inspected; source implementation not reviewed; no deployment or destructive test executed.
- Confidence: medium

## Project purpose

Chaos Monkey is a resilience-testing tool that randomly terminates virtual-machine instances and containers in a production environment so engineering teams encounter infrastructure failures more frequently.

## Why this project is used

It is used as a controlled chaos-engineering mechanism to test whether services tolerate the unexpected loss of running instances and containers.

## Core features

- **Random instance termination:** The README describes randomly terminating virtual-machine instances and containers in a production environment.
- **Spinnaker integration:** This repository version is integrated with Spinnaker; the README says applications must be managed by Spinnaker for termination operations.
- **Cloud backend integration:** The README lists Spinnaker-supported backends including AWS, Google Compute Engine, Azure, Kubernetes and Cloud Foundry.
- **Documented backend testing:** The README explicitly says it has been tested with AWS, Google Compute Engine and Kubernetes.

## Technology stack

- Language/runtime: Go; go.mod declares module github.com/Netflix/chaosmonkey/v2 and Go 1.19.
- Dependencies: go.mod lists Viper, pflag, SQL migration and database-driver packages including MySQL, PostgreSQL and SQLite-related dependencies.
- Deployment integration: Spinnaker is a stated requirement for this repository version.
- Infrastructure targets: README lists AWS, Google Compute Engine, Azure, Kubernetes and Cloud Foundry as supported Spinnaker backends; tested backends are AWS, GCE and Kubernetes.
- Database: database drivers are present in go.mod; the README excerpt inspected does not establish which backend is required in each deployment.

## Setup and usage

- README documents local installation with `go get github.com/netflix/chaosmonkey/cmd/chaosmonkey`.
- The README directs operators to the official documentation for configuration and deployment.

## Limitations and caveats

- The README states that applications must be managed with Spinnaker to use instance termination.
- This tool is intentionally destructive: it terminates selected live instances/containers. It should only be operated with explicit scope, safeguards and rollback plans.
- No deployment was performed and no instance termination was executed during this audit.

## Evidence and provenance

- Upstream README: https://github.com/Netflix/chaosmonkey/blob/master/README.md
- Build/dependency manifest: https://github.com/Netflix/chaosmonkey/blob/master/go.mod
- Repository owner/name and default branch cross-checked against GitHub repository search results.
- This dossier records maintainer-documented capabilities. No source build, runtime execution, test suite, deployment, benchmark or security scan was performed.

## Company attribution note

The repository is published under the GitHub account shown above. The catalogue's company-account mapping CSV currently marks this account mapping as unverified; the dossier therefore preserves that caveat instead of presenting the corporate relationship as independently verified.
