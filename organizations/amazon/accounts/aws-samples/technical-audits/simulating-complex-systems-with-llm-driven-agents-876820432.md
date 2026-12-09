# aws-samples/Simulating-Complex-Systems-with-LLM-Driven-Agents

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/Simulating-Complex-Systems-with-LLM-Driven-Agents
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:45:47+00:00

## Project purpose

This repository contains code for an advanced Agent-Based Model (ABM) simulation of energy supply chains, incorporating Large Language Models (LLMs) to represent complex decision-making processes of various agents, including energy producers and utilities. The simulation aims to capture nuanced behaviors, including emotional responses and intricate interactions, going beyond traditional mathematical rule-based ABMs. This is NOT a validated model and serves as an example for someone to learn from. Please see the blog which discuss this repo in more details.

## Why this project is used

This repository contains code for an advanced Agent-Based Model (ABM) simulation of energy supply chains, incorporating Large Language Models (LLMs) to represent complex decision-making processes of various agents, including energy producers and utilities. The simulation aims to capture nuanced behaviors, including emotional responses and intricate interactions, going beyond traditional mathematical rule-based ABMs. This is NOT a validated model and serves as an example for someone to learn from. Please see the blog which discuss this repo in more details.

## Core features

- Integration of LLMs for agent decision-making: Integration of LLMs for agent decision-making
  - Evidence: README.md#Key Features
- Scalable architecture using AWS ParallelCluster and Ray: Scalable architecture using AWS ParallelCluster and Ray
  - Evidence: README.md#Key Features
- Ollama for fast LLM inference: Ollama for fast LLM inference
  - Evidence: README.md#Key Features
- Customizable agent personas (e.g., environmentally conscious, greedy, depressed): Customizable agent personas (e.g., environmentally conscious, greedy, depressed)
  - Evidence: README.md#Key Features
- Analysis of market dynamics, including price competition and regulation effects: Analysis of market dynamics, including price competition and regulation effects
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: joblib, langchain_ollama, networkx, numpy, pandas, plotly, ray, streamlit
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: energyABM_LLM_ollama.py, pcluster_mode/bootstrap.sh, pcluster_mode/rm_ollama_models.sh, pcluster_mode/update_compute_nodes.py

## Setup and usage

- Usage: 1. Run the main simulation script: python energyABM_LLM_ollama.py
- Usage: - To change the number of companies or number of timesteps in the simulation, modify the call to the function run_simulation() at the end of the script:
- Usage: if __name__ == "__main__":
- Usage: run_simulation(num_companies=20, num_steps=50)
- Usage: print("Simulation completed. Check the generated PKL files for saved data.")
- Usage: In this example, run_simulation() is called with 20 companies over 50 time steps.
- Usage: - The simulations should output a series of .pkl files containing the results of the simulations (i.e. simulated data).
- Usage: 2. Analyze results using provided streamlit app. Notice that streamlit creates a server on the head node. You will need to use port forwarding to enable viewing from your local browser. One possible solution is through the use of VisualStudioCode.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/Simulating-Complex-Systems-with-LLM-Driven-Agents/blob/main/README.md
- README SHA: a46f27e2fc0c963f3abcc38f30b2c55c5a9705c2
- Manifests: requirements.txt
- Sampled source files: energyABM_LLM_ollama.py, pcluster_mode/bootstrap.sh, pcluster_mode/rm_ollama_models.sh, pcluster_mode/update_compute_nodes.py
- Git tree state: captured
- Evidence fingerprint: 151f573da83c293c23f79f8e8f14bbea9c2103d376a07b151878fad638f6943a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
