# Azure/AzFilesAuthenticator

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/AzFilesAuthenticator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:28:17+00:00

## Project purpose

This project welcomes contributions and suggestions. Most contributions require you to agree to a Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us the rights to use your contribution. For details, visit https://cla.opensource.microsoft.com.

## Why this project is used

This project welcomes contributions and suggestions. Most contributions require you to agree to a Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us the rights to use your contribution. For details, visit https://cla.opensource.microsoft.com.

## Core features

- **Automatic Monitoring & Refresh:** Checks ticket expiration every minute and proactively refreshes tickets 5 minutes before they expire.: **Automatic Monitoring & Refresh:** Checks ticket expiration every minute and proactively refreshes tickets 5 minutes before they expire.
  - Evidence: README.md#Features
- **Managed Identity Support:** Automatically detects if a mount was created using a Managed Identity (System or User Assigned) and refreshes the token accordingl: **Managed Identity Support:** Automatically detects if a mount was created using a Managed Identity (System or User Assigned) and refreshes the token accordingly.
  - Evidence: README.md#Features
- **System Assigned Managed Identity:** If the mount was created using the system-assigned identity, the daemon will automatically fetch a new token from IMDS and: **System Assigned Managed Identity:** If the mount was created using the system-assigned identity, the daemon will automatically fetch a new token from IMDS and update the Kerberos ticket.
  - Evidence: README.md#Features
- **User Assigned Managed Identity:** If the mount was created using a user-assigned identity (via --imds-client-id), the daemon will use the associated Client ID: **User Assigned Managed Identity:** If the mount was created using a user-assigned identity (via --imds-client-id), the daemon will use the associated Client ID to fetch the correct token and update the ticket.
  - Evidence: README.md#Features
- **Systemd Integration:** Runs as a standard system service.: **Systemd Integration:** Runs as a standard system service.
  - Evidence: README.md#Features
- **Builds** the package inside a Docker container (using Dockerfiles in test/build/): **Builds** the package inside a Docker container (using Dockerfiles in test/build/)
  - Evidence: README.md#What It Does
- **Extracts** the built .deb or .rpm to test/artifacts/ /: **Extracts** the built .deb or .rpm to test/artifacts/ /
  - Evidence: README.md#What It Does
- **Installs** the package on a clean distro image (using Dockerfiles in test/distro_run/): **Installs** the package on a clean distro image (using Dockerfiles in test/distro_run/)
  - Evidence: README.md#What It Does
- **Validates** installed files, libraries, binaries, config, and systemd service: **Validates** installed files, libraries, binaries, config, and systemd service
  - Evidence: README.md#What It Does
- **Runs** azfilesauthmanager --version and verifies the output: **Runs** azfilesauthmanager --version and verifies the output
  - Evidence: README.md#What It Does

## Technology stack

- Languages: Python, C++, Shell, Dockerfile, Makefile, M4, C
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, azure-core, azure-identity
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/azfilesauth.cpp, src/azfilesauthmanager.py, deploy/EV2_PMC/ServiceGroupRoot/Packages/ShellExt/start.sh, include/azfilesauth.h

## Setup and usage

- Installation: You can install the Azure Files Authentication Manager from Microsoft packages or build it from source.
- Installation & Usage: The azfilesrefresh service is installed automatically with the package.
- Installation & Usage: **Start the service:**
- Installation & Usage: sudo systemctl start azfilesrefresh
- Installation & Usage: **Start and enable the service to persist across reboots:**
- Installation & Usage: sudo systemctl enable --now azfilesrefresh
- Installation & Usage: > **Important:** Without enable, the service will not restart after a reboot and your Kerberos tickets will expire, causing mount failures.
- Installation & Usage: **Check the status:**

## Limitations and caveats

- Security Notes: - All operations performed by the Azure Files Authentication Manager tool require root privileges to ensure secure handling of authentication credentials.

## Evidence and provenance

- README: https://github.com/Azure/AzFilesAuthenticator/blob/main/README.md
- README SHA: eab0e1aeea437637834c039dbfe1232cf6518ef3
- Manifests: requirements.txt
- Sampled source files: src/azfilesauth.cpp, src/azfilesauthmanager.py, deploy/EV2_PMC/ServiceGroupRoot/Packages/ShellExt/start.sh, include/azfilesauth.h
- Git tree state: captured
- Evidence fingerprint: 106033309898c5c720a573fb5fc39849cfdbf686f2bab01e90a2bd29c90257d6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
