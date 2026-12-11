# siemens/lichos-build-system

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/lichos-build-system
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:22:23+00:00

## Project purpose

lichoscli coordinates distribution development using a general purpose set of tools like a git hosting platform with CI, a container runtime and a package repository. A team that already operates these services can reuse them for package builds and multi-package changes. It integrates all of that to provide a distribution-relevant view in one place.

## Why this project is used

lichoscli coordinates distribution development using a general purpose set of tools like a git hosting platform with CI, a container runtime and a package repository. A team that already operates these services can reuse them for package builds and multi-package changes. It integrates all of that to provide a distribution-relevant view in one place.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: GitPython, argcomplete, cachetools, diskcache, packaging, python-dateutil, python-gitlab, pyyaml, requests, xdg
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lichoscli/__main__.py, lichoscli/cli.py, lichoscli/core/__init__.py, lichoscli/core/config.py

## Setup and usage

- Installation: lichoscli needs Python 3.10 or newer and Git, and installs with
- Installation: pipx. INSTALL.md covers installing it
- Installation: and setting up shell completion.
- Quick start: After running lichoscli setup list the packages of a distribution:
- Quick start: $ lichoscli --host salsa.debian.org --pkg-group systemd-team list
- Quick start: Name Type Enabled Branch
- Quick start: ----------------- ------------------- ------- -------------
- Quick start: casync debian/salsa-ci.yml enabled master

## Limitations and caveats

- lichoscli - git hosting platform CLI tool for Linux package and distro development: lichoscli coordinates distribution development using a general purpose set of tools like a git hosting platform
- lichoscli - git hosting platform CLI tool for Linux package and distro development: with CI, a container runtime and a package repository. A team that already
- lichoscli - git hosting platform CLI tool for Linux package and distro development: operates these services can reuse them for package builds and multi-package
- lichoscli - git hosting platform CLI tool for Linux package and distro development: changes. It integrates all of that to provide a distribution-relevant view in one place.
- lichoscli - git hosting platform CLI tool for Linux package and distro development: | Distribution need | Provided by | Supported today |
- lichoscli - git hosting platform CLI tool for Linux package and distro development: | Package sources, review, permissions | Git hosting platform | GitLab |
- lichoscli - git hosting platform CLI tool for Linux package and distro development: | Build farm and build logs | The platform's CI | GitLab CI |
- lichoscli - git hosting platform CLI tool for Linux package and distro development: | Build environment, locally and in CI | Container runtime | Docker, Podman |

## Evidence and provenance

- README: https://github.com/siemens/lichos-build-system/blob/main/README.md
- README SHA: 80e711108e628dd0824c40d1451e22e3939cdc44
- Manifests: pyproject.toml, lichoscli/commands/setup.py
- Sampled source files: lichoscli/__main__.py, lichoscli/cli.py, lichoscli/core/__init__.py, lichoscli/core/config.py
- Git tree state: captured
- Evidence fingerprint: 36163a9dc422c1c321a6ee73a13bc3ef68ae914808dd5c78085485e8f31d3e37

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
