# microsoft/BaselineManagement

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/BaselineManagement
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:32:59+00:00

## Project purpose

Master:

## Why this project is used

Conversion tool used to Convert Group Policy baselines into DSC

## Core features

- **Security settings that are producing errors**: **Security settings that are producing errors**
  - Evidence: README.md#Known gaps in capability
- Network_security_Configure_encryption_types_allowed_for_Kerberos: if multiple values are selected, the value will not resolve to a name and will produce an erro: Network_security_Configure_encryption_types_allowed_for_Kerberos: if multiple values are selected, the value will not resolve to a name and will produce an error. This will have to be resolved in SecurityPolicyDSC.
  - Evidence: README.md#Known gaps in capability
- Network_access_Restrict_clients_allowed_to_make_remote_calls_to_SAM: the format of the value for this setting is causing the MOF to not compile correctly. The o: Network_access_Restrict_clients_allowed_to_make_remote_calls_to_SAM: the format of the value for this setting is causing the MOF to not compile correctly. The only workaround for now is to not include the setting or manually set it in the MOF (if the correct value is known).
  - Evidence: README.md#Known gaps in capability
- Minimum_password_length_audit: this is a new setting that hasn't been mapped yet in SecurityPolicyDsc.: Minimum_password_length_audit: this is a new setting that hasn't been mapped yet in SecurityPolicyDsc.
  - Evidence: README.md#Known gaps in capability
- **Not all Group Policy settings have DSC resources, or parsers**: **Not all Group Policy settings have DSC resources, or parsers**
  - Evidence: README.md#Known gaps in capability
- Some are tracked in the Issues list but it is likely there are many edge cases not yet covered.: Some are tracked in the Issues list but it is likely there are many edge cases not yet covered.
  - Evidence: README.md#Known gaps in capability

## Technology stack

- Languages: PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/BaselineManagement/blob/main/README.md
- README SHA: 3536dccecbfe580d8da9a50e49652fb1e0640479
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 19881597cd2c560097b4070d40b44a19f3b4d3669ebcc3d3bfa962fd43d21080

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
