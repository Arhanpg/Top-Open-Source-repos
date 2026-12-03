---
repository: openbao/openbao
url: https://github.com/openbao/openbao
category: cybersecurity-defensive-security
subcategory: secrets-management
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, go.mod, MPL-2.0 LICENSE and governance/security notices inspected
---

# openbao/openbao

**GitHub:** [https://github.com/openbao/openbao](https://github.com/openbao/openbao)  
**Category:** Cybersecurity and defensive security / secrets and key management  
**Default branch:** `main`  
**Audit status:** Manual static review of the secrets-management service, Go module and Mozilla Public License. No server, storage backend, auth method or production secret engine was configured.

## Technology stack

- **Language/runtime:** Go 1.27.0 in the inspected `go.mod`.
- **Core service:** Go-based API server/CLI with separate API and SDK modules.
- **Storage/backends:** README describes encrypted secret storage and multiple persistent storage options, including disk and PostgreSQL.
- **Security features:** Authentication methods, policy-based authorization, audit logging, dynamic secrets, certificate/key management and cryptographic transit operations are described in the documentation.
- **License:** Mozilla Public License 2.0 (MPL-2.0).

## Core features

- Stores and distributes sensitive data such as application secrets, certificates and cryptographic keys.
- Encrypts secret values before persistence so raw access to the storage backend is not sufficient to read stored secrets.
- Supports access policies and audit records for tracking who accessed which secrets.
- Provides key/credential lifecycle features such as rotation and dynamic secrets.
- Exposes APIs and client SDKs for applications and infrastructure.
- Project governance is community-run under OpenSSF; README describes open governance and responsible security disclosure.

## Why and how it is useful

OpenBao is useful for centralizing secrets and key management across applications, CI/CD and infrastructure. It provides a service boundary for authentication, authorization, secure storage and auditing rather than leaving credentials embedded in source code or deployment files.

## Evidence and verification status

- [Upstream README](https://github.com/openbao/openbao/blob/main/README.md)
- [Go module](https://github.com/openbao/openbao/blob/main/go.mod)
- [LICENSE](https://github.com/openbao/openbao/blob/main/LICENSE)
- [Project charter](https://github.com/openbao/openbao/blob/main/CHARTER.md)
- Verified: Go version, project role, stated feature groups, API/SDK structure, MPL-2.0 license and community governance reference.
- **Operational caveat:** A secrets-management service becomes part of an organization's critical trust boundary. Production deployment requires careful initialization/unseal or key-management procedures, identity/policy design, storage backup, audit protection, upgrades and disaster recovery.
- **License caveat:** MPL-2.0 is file-level copyleft. Review notices for modified MPL-covered files and any additional third-party components before redistribution.
- Not verified: cryptographic implementation, storage confidentiality, audit-log integrity, availability, performance, plugin compatibility or production security.
