# microsoft/WindowsAgentArena

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/WindowsAgentArena](https://github.com/microsoft/WindowsAgentArena)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/WindowsAgentArena/blob/main/README.md)
- README blob SHA: d4b26caff094a182d686b33232843fafe6ac070d
- README bytes captured: 24513
- README truncated at capture limit: False
- Repository ID: 835317697
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Windows Agent Arena (WAA) 🪟 is a scalable OS platform for testing and benchmarking of multi-modal AI agents.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:10:26+00:00

### Short excerpt (up to 300 words)

> **Windows Agent Arena (WAA)

### README headings

- 📢 Updates
- 📚 Citation
- ☝️ Pre-requisites:
- Install the required dependencies in your python environment
- conda activate winarena
- 💻 Local deployment (WSL or Linux)
- 1. Configuration file
- 2. Prepare the Windows Arena Docker Image
- 2.1 Pull the WinArena-Base Image from Docker Hub
- 2.2 Build the WinArena Image Locally
- If there are any changes in 'Dockerfile-WinArena-Base', use the --build-base-image flag to build also the base image locally
- ./build-container-image.sh --build-base-image true
- For other build options:
- ./build-container-image.sh --help
- 3. Prepare the Windows 11 VM
- 3.1 Download Windows 11 Evaluation .iso file:
- 3.2 Automatic Setup of the Windows 11 golden image:
- Additional Notes
- 4. Deploying the agent in the arena
- 4.1 Running the base benchmark
- For client/agent options:
- ./run-local.sh --help
- Available Configurations
- 4.2 Local development tips
- 🌐 Azure Deployment -> Parallelizing the benchmark
- 1. Set up the Azure resource group:
- 2. Uploading Windows 11 and Docker images to Azure
- 3. Environment configurations and deployment
- If multiple tenants or subscriptions, make sure to select the right ones with:
- az login --use-device-code --tenant "<YOUR_AZURE_AD_TENANT_ID>"

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> **Windows Agent Arena (WAA)

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,042,315 |
| Cuda | 62,201 |
| Shell | 39,999 |
| PowerShell | 25,949 |
| JavaScript | 8,134 |
| C++ | 7,002 |
| Batchfile | 846 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: azure-ai-ml, azure-identity, azureml-core, azureml-dataset-runtime, pandas
- src/win-arena-container/client/requirements.txt (capture: captured) — dependency clues: ImageHash, LnkParse3, Pillow, PyGetWindow, PyYaml, accelerate, addict, anthropic, anytree, backoff, beautifulsoup4, borb, chardet, cssselect, dashscope, easyocr, einops, fabric, fastdtw, flask
- src/win-arena-container/client/desktop_env/controllers/setup.py (capture: captured)
- src/win-arena-container/client/mm_agents/navi/requirements.txt (capture: captured) — dependency clues: addict, matplotlib, pillow, pycocotools, pytesseract, tiktoken, timm, transformers, yapf
- src/win-arena-container/vm/setup/server/requirements.txt (capture: captured) — dependency clues: Pillow, PyAutoGUI, flask, lxml, numpy, pygame, pygetwindow, python3-xlib, requests, screeninfo, send2trash
- src/win-arena-container/client/mm_agents/navi/screenparsing_oss/webparse/requirements.txt (capture: captured) — dependency clues: opencv-python, playwright, pyautogui

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 926
- Forks at capture: 109
- Last updated: 2026-12-04T04:31:05Z
- Last pushed: 2026-10-26T18:14:01Z
- Topics: agentic, ai, ai-agent, ai-benchmark, ai-research, computer, computer-use, desktop-agent, windows

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/WindowsAgentArena)
- [README](https://github.com/microsoft/WindowsAgentArena/blob/main/README.md)
- [Issues](https://github.com/microsoft/WindowsAgentArena/issues)
- [Releases](https://github.com/microsoft/WindowsAgentArena/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
