# aws-samples/aws-central-alb-ingress-for-private-eks-terraform

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-central-alb-ingress-for-private-eks-terraform](https://github.com/aws-samples/aws-central-alb-ingress-for-private-eks-terraform)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-central-alb-ingress-for-private-eks-terraform/blob/main/README.md)
- README blob SHA: d3bb5d14528e5e12a1175fdc35b16458d050359b
- README bytes captured: 13513
- README truncated at capture limit: False
- Repository ID: 451613437
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T14:51:08+00:00

### Short excerpt (up to 300 words)

> See CONTRIBUTING for more

### README headings

- Central Application Loadbalancer Ingress for private EKS VPCs Terraform
- Solution diagram and data flow
- Solution Concerns:
- Walk-through
- Repository structure
- Detailed setup
- Setup eks-service-account
- 1. Create terraform state bucket for this account by executing the following command in terminal. The s3 bucket-name used in the code base is `eks-service-account`
- 2. Update the s3 bucket name created in the above step 1 to terraform backends (terraform/backend.tf) for roles, networking-setup and eks-cluster-setup directories
- 3. Create IAM Roles
- 4. Networking setup
- 5. Upload the Nginx ingress to the ECR repository
- 6. EKS Cluster Setup
- 7. Deploy nginx-ingress-controller
- Setup central-internet-account
- 1. Create terraform state bucket for this account by running this command in terminal:
- 2. Update the s3 bucket name created in the preceding step to Terraform backends (terraform/backend.tf) for roles, networking-setup directories
- 3. Networking Setup
- Adding a new VPC Connection/Account
- Cleaning up
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 42,016 |
| Shell | 1,302 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 14
- Forks at capture: 5
- Last updated: 2026-03-06T22:15:30Z
- Last pushed: 2022-02-07T11:17:25Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-central-alb-ingress-for-private-eks-terraform)
- [README](https://github.com/aws-samples/aws-central-alb-ingress-for-private-eks-terraform/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-central-alb-ingress-for-private-eks-terraform/issues)
- [Releases](https://github.com/aws-samples/aws-central-alb-ingress-for-private-eks-terraform/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
