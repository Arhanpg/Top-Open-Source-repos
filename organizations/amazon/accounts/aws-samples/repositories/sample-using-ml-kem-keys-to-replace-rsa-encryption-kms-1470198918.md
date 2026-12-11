# aws-samples/sample-using-ml-kem-keys-to-replace-rsa-encryption-kms

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-using-ml-kem-keys-to-replace-rsa-encryption-kms](https://github.com/aws-samples/sample-using-ml-kem-keys-to-replace-rsa-encryption-kms)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-using-ml-kem-keys-to-replace-rsa-encryption-kms/blob/main/README.md)
- README blob SHA: 6c2bdc8d928d4e32e675e477c7311cc5f69c0a33
- README bytes captured: 5527
- README truncated at capture limit: False
- Repository ID: 1470198918
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:17:23+00:00

### Short excerpt (up to 300 words)

> KEY_ARN=arn:aws:kms:us-east-1:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab printf 'Hello, post-quantum Python 3.10 or later Before encrypting, make sure

### README headings

- Using ML-KEM keys to replace RSA encryption for AWS KMS
- Requirements
- Setup
- Usage
- Encrypt with the key's public key (needs kms:GetPublicKey).
- Use --public-key <file.pem> instead of --kms-key-arn to encrypt without calling AWS KMS.
- Decrypt (needs kms:Decapsulate).
- Tests
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Usage

> KEY_ARN=arn:aws:kms:us-east-1:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab printf 'Hello, post-quantum

### Technology and requirements: Requirements

> Python 3.10 or later

### Limitations and security: Security

> Before encrypting, make sure

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 36,251 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: boto3, cryptography

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-01T00:18:43Z
- Last pushed: 2026-11-24T14:13:04Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-using-ml-kem-keys-to-replace-rsa-encryption-kms)
- [README](https://github.com/aws-samples/sample-using-ml-kem-keys-to-replace-rsa-encryption-kms/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-using-ml-kem-keys-to-replace-rsa-encryption-kms/issues)
- [Releases](https://github.com/aws-samples/sample-using-ml-kem-keys-to-replace-rsa-encryption-kms/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
