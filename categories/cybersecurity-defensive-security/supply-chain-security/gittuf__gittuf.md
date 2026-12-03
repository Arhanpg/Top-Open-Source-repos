---
repository: gittuf/gittuf
url: https://github.com/gittuf/gittuf
category: cybersecurity-defensive-security
subcategory: supply-chain-security
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, go.mod, Apache-2.0 LICENSE and beta status notice inspected
---

# gittuf/gittuf

**GitHub:** [https://github.com/gittuf/gittuf](https://github.com/gittuf/gittuf)  
**Category:** Cybersecurity and defensive security / Git repository integrity and supply-chain security  
**Default branch:** `main`  
**Audit status:** Manual static review of the Git security model, Go module dependencies, signing integrations and project maturity notice. No repository policy was initialized or verified.

## Technology stack

- **Language/runtime:** Go 1.27.3.
- **Git integration:** Uses Go Git libraries and Git repository metadata to apply security policies independently of a hosting forge.
- **Signing/attestation ecosystem:** Dependencies include Sigstore/cosign, Fulcio, gitsign, in-toto attestations and SSH signing.
- **CLI:** Cobra-based command-line application with terminal UI dependencies.
- **License:** Apache-2.0.

## Core features

- Adds security policy and verification mechanisms to Git repositories.
- Aims to reduce reliance on a Git hosting provider as the single trust point for validating repository changes.
- Provides policy metadata and mechanisms for independently checking whether changes satisfy expected repository security rules.
- README describes versioned gittuf metadata and a platform-agnostic design that can work across different source-control forges.
- Integrates with the broader Sigstore and software-supply-chain attestation ecosystem.

## Why and how it is useful

gittuf is useful for teams that want security policies and repository-change verification to be portable across hosting providers. It adds a layer of cryptographic policy evidence around Git history and repository changes rather than relying only on settings configured in a particular forge.

## Evidence and verification status

- [Upstream README](https://github.com/gittuf/gittuf/blob/main/README.md)
- [Go module](https://github.com/gittuf/gittuf/blob/main/go.mod)
- [LICENSE](https://github.com/gittuf/gittuf/blob/main/LICENSE)
- [Getting started guide](https://github.com/gittuf/gittuf/blob/main/docs/get-started.md)
- Verified: stated architecture, Go version, policy/security purpose, signing/attestation dependency families and Apache-2.0 license.
- **Maturity caveat:** README explicitly labels gittuf as beta and recommends trying it alongside existing forge security mechanisms rather than treating it as a sole production control.
- **Operational caveat:** Repository policy metadata and signing identities become part of the trust model. Define key ownership, recovery, delegation and verification procedures before relying on gittuf to protect critical repositories.
- Not verified: signature verification, policy enforcement, metadata migration, interoperability across forges, threat resistance or production suitability.
