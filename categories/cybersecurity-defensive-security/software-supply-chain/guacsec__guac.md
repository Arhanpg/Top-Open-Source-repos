---
repository: guacsec/guac
url: https://github.com/guacsec/guac
category: cybersecurity-defensive-security
subcategory: software-supply-chain
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, go.mod, Apache-2.0 LICENSE and collector/storage architecture inspected
---

# guacsec/guac

**GitHub:** [https://github.com/guacsec/guac](https://github.com/guacsec/guac)  
**Category:** Cybersecurity and defensive security / software supply-chain transparency  
**Default branch:** `main`  
**Audit status:** Manual static review of the supply-chain metadata graph, Go dependency/build manifest and license. No GUAC services, collectors or GraphQL queries were run.

## Technology stack

- **Language/runtime:** Go 1.27.0.
- **Data model:** Graph of normalized software artifacts and relationships between packages, sources, build/provenance attestations, vulnerabilities and other supply-chain evidence.
- **APIs/query:** GraphQL and REST API components are present in the repository.
- **Collectors/integrations:** Go dependencies include Syft, OSV Scanner, CycloneDX, SPDX, OpenVEX, in-toto, Sigstore, deps.dev and cloud/object-store integrations.
- **Storage/message infrastructure:** Repository dependencies and deployment examples include graph stores such as ArangoDB/Neo4j, relational/key-value backends and NATS-based components; selected topology depends on deployment configuration.
- **License:** Apache-2.0.

## Core features

- Aggregates software supply-chain metadata from multiple scanners, SBOM/provenance formats and vulnerability sources.
- Normalizes artifact identities and represents relationships in a graph.
- Supports querying the graph for audit, policy, risk and developer-assistance use cases.
- Includes ingestion, collector, graph API and deployment components.
- README positions GUAC as an aggregation/synthesis layer rather than a replacement for tools that generate SBOMs, attestations or vulnerability findings.
- Project is identified by its README as an OpenSSF incubating project.

## Why and how it is useful

GUAC is useful for organizations that need to correlate software supply-chain evidence across projects and dependencies rather than examining SBOMs, vulnerability reports and provenance attestations independently. A graph makes it possible to ask higher-level questions about artifact composition, provenance and risk relationships.

## Evidence and verification status

- [Upstream README](https://github.com/guacsec/guac/blob/main/README.md)
- [Go module](https://github.com/guacsec/guac/blob/main/go.mod)
- [LICENSE](https://github.com/guacsec/guac/blob/main/LICENSE)
- [Architecture documentation](https://github.com/guacsec/guac/tree/main/docs)
- Verified: project purpose, graph/aggregation model, Go version, major collector/data-format dependencies and Apache-2.0 license.
- **Deployment caveat:** GUAC is a multi-component system. Storage backend, message broker, collectors, ingestion paths and APIs must be configured for the organization's desired metadata sources.
- **Data-quality caveat:** GUAC can only correlate the metadata it receives. Incomplete SBOMs, incorrect package identities or missing provenance/vulnerability inputs can produce an incomplete graph.
- Not verified: collector coverage, graph correctness, query performance, connector reliability, scalability or production deployment.
