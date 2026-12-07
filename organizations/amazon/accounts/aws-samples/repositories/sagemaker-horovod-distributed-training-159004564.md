# aws-samples/sagemaker-horovod-distributed-training

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sagemaker-horovod-distributed-training](https://github.com/aws-samples/sagemaker-horovod-distributed-training)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/sagemaker-horovod-distributed-training/blob/master/README.md)
- README blob SHA: 3bac0f51bc7758c82ca6157aa5306f6296cb483b
- README bytes captured: 7950
- README truncated at capture limit: False
- Repository ID: 159004564
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Distributed training with SageMaker's script mode using Horovod distributed deep learning framework

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T01:30:45+00:00

### Short excerpt (up to 300 words)

> No README excerpt captured. Use the upstream README link.

### README headings

- Sagemaker Distributed Training with Parameter Server and Horovod
- Distributed training with SageMaker's script mode using Parameter Server and Horovod
- A. SageMaker's Distributed Training Framework based on Parameter Servers
- B. SageMaker's Horovod Distributed Training Framework
- C. Further improving performance by co-locating compute instances.
- Steps for launching Jupyter Notebook:
- Select one of the following AWS Regions in your AWS console:
- Open SageMaker Console by clicking on "Services" and searching for Sagemaker
- Navigate to SageMaker Notebooks
- Create a SageMaker Notebook Instance
- Give the SageMaker Notebook Instance a name (note that '_' are not allowed).
- From the drop-down menu, select a compute instance type for your Jupyter Notebook. We recommend 'ml.t2.medium' for lowest cost.
- In 'Permissions and encryption' pane click on "Create a new role".
- Select "Any S3 bucket" and click on "Create role"
- You will see a newly created IAM SageMaker role
- We now need to add a few more security policies to our newly created IAM SageMaker role.
- Click on newly created IAM SageMaker role
- Click on "Attach Policies" button
- Search for "EC2Container" and add AmazonEC2ContanerRegistryFullAccess policy (click on the radio button to the left)
- Search for "VPC" and add AmazonVPCAccess policy (click on the radio button to the left)
- Click on "Attach Policies" button. Your policy list for the SageMaker IAM role should look like this:
- We need a custom policy to allow full access to CloudFormation service.
- Give your policy a name and click on "Create Policy"
- Your policy list for the SageMaker IAM role should look like this:
- Switch to the previous browser tab with SageMaker Notebook (you may close browser tab with IAM service), scroll down to "Git Repositories", click on "Repository" and select "Add Repository to Amazon SageMaker"
- Select 'GitHub repository icon', give it a name, past repo's URL (https://github.com/aws-samples/sagemaker-horovod-distributed-training) and click on "Add repository"
- If successful, you will see the Git repo listed under SageMaker Git Repositories:
- You can now close this browser's tab and go back to the previous tab where we were creating the notebook. Click on "refresh" button on Git Repositories pane. The github repo's name should now be available in the drop-down list. Select it and click on "Create Notebook Instance" at the bottom of the page.
- You will see your notebook in "Pending" status. It will take a few minutes for the Jupyter Server to start up and clone your repo. When the status changes to "InService", click on "Open Jupyter" next to the status.
- You will now see in a separate browser tab a familar Jupyter Notebook interface. Click on the file icon and you will see the repository that was checked out. Navigate into 'notebooks' directory and open two notebooks there:

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

No selected README section excerpts were captured.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 4,670,748 |
| Python | 25,010 |
| C | 894 |
| Shell | 679 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 32
- Forks at capture: 13
- Last updated: 2026-01-22T02:17:21Z
- Last pushed: 2019-11-18T15:05:21Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sagemaker-horovod-distributed-training)
- [README](https://github.com/aws-samples/sagemaker-horovod-distributed-training/blob/master/README.md)
- [Issues](https://github.com/aws-samples/sagemaker-horovod-distributed-training/issues)
- [Releases](https://github.com/aws-samples/sagemaker-horovod-distributed-training/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
