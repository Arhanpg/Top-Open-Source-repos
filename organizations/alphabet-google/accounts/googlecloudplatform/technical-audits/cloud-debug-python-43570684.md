# GoogleCloudPlatform/cloud-debug-python

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-debug-python
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:42:24+00:00

## Project purpose

Snapshot debugger agent for Python 3.6, Python 3.7, Python 3.8, Python 3.9, and Python 3.10.

## Why this project is used

Python Cloud Debugger

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C++, Shell, Starlark, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: firebase_admin, flask, pyyaml
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/googleclouddebugger/__main__.py, firebase-sample/app.py, src/build-wheels.sh, src/build.sh

## Setup and usage

- Installation: The easiest way to install the Python Cloud Debugger is with PyPI:
- Installation: pip install google-python-cloud-debugger
- Installation: You can also build the agent from source code:
- Installation: git clone https://github.com/GoogleCloudPlatform/cloud-debug-python.git
- Installation: cd cloud-debug-python/src/
- Installation: pip install dist/google_python_cloud_debugger-*.whl
- Installation: Note that the build script assumes some dependencies. To install these
- Installation: dependencies on Debian, run this command:

## Limitations and caveats

- Google Cloud Platform: 1. First, make sure that the VM has the
- Google Cloud Platform: 2. Install the Python debugger agent as explained in the
- Google Cloud Platform: Installation section.
- Google Cloud Platform: 3. Enable the debugger in your application:
- Google Cloud Platform: # Attach Python Cloud Debugger
- Google Cloud Platform: import googleclouddebugger
- Google Cloud Platform: googleclouddebugger.enable(module='[MODULE]', version='[VERSION]')
- Google Cloud Platform: * [MODULE] is the name of your app. This, along with the version, is

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-debug-python/blob/main/README.md
- README SHA: 9f171b47e59e2221f19b2ef61d4f751557f851f7
- Manifests: requirements.txt, alpine/Dockerfile, firebase-sample/requirements.txt, src/setup.py
- Sampled source files: src/googleclouddebugger/__main__.py, firebase-sample/app.py, src/build-wheels.sh, src/build.sh
- Git tree state: captured
- Evidence fingerprint: 39f530cbd3943c4bce8e82a947bb318f65a8f8b2ca645099537118f0e63f763d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
