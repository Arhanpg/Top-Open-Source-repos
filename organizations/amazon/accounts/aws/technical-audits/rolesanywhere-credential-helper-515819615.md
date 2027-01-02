# aws/rolesanywhere-credential-helper

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/rolesanywhere-credential-helper
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:28:00+00:00

## Project purpose

The rolesanywhere-credential-helper implements the signing process for the AWS IAM Roles Anywhere CreateSession API. It returns temporary credentials in a standard JSON format compatible with the credential_process feature available across AWS SDKs. For more information, see the AWS IAM Roles Anywhere documentation.

## Why this project is used

The rolesanywhere-credential-helper implements the signing process for the AWS IAM Roles Anywhere CreateSession API. It returns temporary credentials in a standard JSON format compatible with the credential_process feature available across AWS SDKs. For more information, see the AWS IAM Roles Anywhere documentation.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Nix, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/cloudflare/circl, github.com/google/go-tpm, github.com/inconshreveable/mousetrap, github.com/miekg/pkcs11, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stefanberger/go-pkcs11uri, golang.org/x/crypto, golang.org/x/net, golang.org/x/sys, golang.org/x/term
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, cmd/credential_process.go, cmd/credentials.go, cmd/credentials_test.go

## Setup and usage

- Quick Start: docker pull public.ecr.aws/rolesanywhere/credential-helper:latest
- Quick Start: The official Docker image is available from the AWS ECR Public Gallery at gallery.ecr.aws/rolesanywhere/credential-helper.
- Quick Start: See the Docker image documentation for more information.
- Usage: aws_signing_helper supports these commands:
- Usage: * read-certificate-data
- Usage: For full command documentation, including available environment variables, see theCredential helper reference.
- Quick Start: docker pull public.ecr.aws/rolesanywhere/credential-helper:latest
- Quick Start: The official Docker image is available from the AWS ECR Public Gallery at gallery.ecr.aws/rolesanywhere/credential-helper.

## Limitations and caveats

- Platform-Independent Cryptographic Token Interface (PKCS#11): The credential helper supports using a PKCS#11 URI instead of a filename to use certificates and keys from hardware or software PKCS#11 tokens/HSMs. For help with URIs, consult this documentation or use the read-certificate-data command. Most Linux systems use p11-kit to provide configuration of PKCS#11 providers. If your system lacks p11-kit, use 
- Trusted Platform Module (TPMv2): The credential helper supports private key files containing a TPM wrapped key in the -----BEGIN TSS2 PRIVATE KEY----- format. You can use such a file as you would any plain key file:
- Trusted Platform Module (TPMv2): aws_signing_helper credential-process \
- Trusted Platform Module (TPMv2): --certificate client-cert.pem \
- Trusted Platform Module (TPMv2): --private-key tpm-key.pem \
- Trusted Platform Module (TPMv2): --role-arn arn:aws:iam::123456789012:role/MyRole \
- Trusted Platform Module (TPMv2): --trust-anchor-arn arn:aws:rolesanywhere:us-east-1:123456789012:trust-anchor/abcdef1234567890
- Trusted Platform Module (TPMv2): You can also use a TPM key handle:

## Evidence and provenance

- README: https://github.com/aws/rolesanywhere-credential-helper/blob/main/README.md
- README SHA: 5f40fffefce37e944e4e39e8b89741a27d35b6ad
- Manifests: go.mod, Makefile, docker_image_resources/Dockerfile, .github/docker_images/amazonlinux-2023-aarch64/Dockerfile, .github/docker_images/amazonlinux-2023-x86_64/Dockerfile
- Sampled source files: main.go, cmd/credential_process.go, cmd/credentials.go, cmd/credentials_test.go
- Git tree state: captured
- Evidence fingerprint: 7d0a086adf8ab38a03be6d8be9698fdcc6b38b87872f1dcd6490f3d670f8aa94

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
