# aws-samples/deepseek-using-vllm-on-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/deepseek-using-vllm-on-eks](https://github.com/aws-samples/deepseek-using-vllm-on-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/deepseek-using-vllm-on-eks/blob/main/README.md)
- README blob SHA: 1af0ed2b71818c84fe00ff1103955ce8039e9f82
- README bytes captured: 9137
- README truncated at capture limit: False
- Repository ID: 924324802
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T22:52:51+00:00

### Short excerpt (up to 300 words)

> git clone https://github.com/vllm-project/vllm cd

### README headings

- Hosting DeepSeek-R1 on Amazon EKS
- Deploying DeepSeek-R1 on Amazon EKS Auto Mode
- PreReqs
- Create an Amazon  EKS Cluster w/ Auto Mode using Terraform
- Clone the GitHub repo with the manifests
- Apply the Terraform configuration
- Deploy  DeepSeek Model
- Configuring Node Pools
- Customizing Helm Chart Values
- Let's start by just enabling the GPU based option:
- Check the pods in the 'deepseek' namespace
- Wait for the pod to reach the 'Running' state
- Verify that a new Node has been created
- Check the logs to confirm that vLLM has started
- Select the command based on the accelerator you choose to deploy.
- Interact with the LLM
- Set up a proxy to forward the service port to your local terminal
- We are exposing Neuron based on port 8080 and GPU based on port 8081
- Send a curl request to the model (change the port according to the accelerator you are using)
- Build a Chatbot UI for the Model
- Retrieve the ECR repository URI created by Terraform
- Build the container image for the Chatbot UI
- Login to ECR and push the image
- Update the deployment manifest to use the image
- Generate a random password for the Chatbot UI login
- Deploy the UI and create the ingress class required for load balancers
- Get the URL for the load balancer to access the application
- Disclaimer

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Now, let's clone the official vLLM repo and use its official container image with the neuron drivers installed

> git clone https://github.com/vllm-project/vllm cd

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 8,973 |
| Python | 3,812 |
| Smarty | 1,812 |
| Dockerfile | 464 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- vllm-chart/Chart.yaml (capture: captured)
- chatbot-ui/application/Dockerfile (capture: captured)
- chatbot-ui/application/requirements.txt (capture: captured) — dependency clues: Jinja2, MarkupSafe, PyYAML, Pygments, aiofiles, annotated-types, anyio, certifi, charset-normalizer, click, fastapi, ffmpy, filelock, fsspec, gradio, gradio_client, h11, httpcore, httpx, huggingface-hub

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 69
- Forks at capture: 26
- Last updated: 2026-06-25T06:19:14Z
- Last pushed: 2026-03-03T06:20:30Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/deepseek-using-vllm-on-eks)
- [README](https://github.com/aws-samples/deepseek-using-vllm-on-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/deepseek-using-vllm-on-eks/issues)
- [Releases](https://github.com/aws-samples/deepseek-using-vllm-on-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
