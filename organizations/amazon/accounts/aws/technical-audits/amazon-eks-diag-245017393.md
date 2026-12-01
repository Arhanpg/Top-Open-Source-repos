# aws/amazon-eks-diag

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-eks-diag
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:59:35+00:00

## Project purpose

amazon-eks-diag is a PowerShell module to help Amazon EKS users gather diagnostic information from their Amazon EC2 Windows worker nodes. The module is executed in a local PowerShell session on each worker node. The module will gather the local diagnostic information for this node only, and compresses the information into an archive. For security, the archive is left on the local file system for the system administrator to choose an apropriate mechanism for retrieving the archive.

## Why this project is used

amazon-eks-diag is a PowerShell module to help Amazon EKS users gather diagnostic information from their Amazon EC2 Windows worker nodes. The module is executed in a local PowerShell session on each worker node. The module will gather the local diagnostic information for this node only, and compresses the information into an archive. For security, the archive is left on the local file system for the system administrator to choose an apropriate mechanism for retrieving the archive.

## Core features

No separately supported feature list extracted.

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

- Usage: The module needs to be run on an EC2 Windows worker node. There are many ways of distributing the module to a node. The most straight forward is using the AWS.Tools.S3 SDK to upload the module to S3, and then download it on the node. Example:
- Usage: 1. Compress the amazon-eks-diag module directory, and write the archive to S3
- Usage: Compress-Archive -Path .\amazon-eks-diag\ -DestinationPath .\amazon-eks-diag.zip
- Usage: Write-S3Object -BucketName my-bucket -Key modules/amazon-eks-diag.zip -File .\amazon-eks-diag.zip
- Usage: 2. On your node, download the archive and extract it
- Usage: Read-S3Object -BucketName my-bucket -Key modules/amazon-eks-diag.zip -File .\amazon-eks-diag.zip
- Usage: Expand-Archive -Path .\amazon-eks-diag.zip -DestinationPath .\
- Usage: 3. Open a powershell session with the appropriate elevation, import the module, and execute the diagnostic tool

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/amazon-eks-diag/blob/master/README.md
- README SHA: 94c4c312753dda7d46eb2dc8f39216134c572c7c
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: a9384239a9177d80b4bcf960bf1a53b636d6b72e7b513ea76df2b84472c68192

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
