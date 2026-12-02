# baidu/cluster-api-provider-baiducloud

- Company: Baidu
- GitHub account: [baidu](https://github.com/baidu)
- Repository: https://github.com/baidu/cluster-api-provider-baiducloud
- Default branch inspected: master
- Repository ID: 155509282
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary package/build metadata and selected implementation files inspected; no build, tests, device/host integration, cloud API call, deployment or runtime validation executed.
- Confidence: high for README/source-described features and identified implementation gaps; medium for compatibility interpretation.

## Project purpose

Cluster API Provider BaiduCloud is an early Go-based infrastructure provider prototype for Kubernetes Cluster API. It connects the historical Cluster API `v1alpha1` Cluster/Machine controller model with Baidu Cloud CCE and BCC APIs to create and configure control-plane and worker virtual machines.

## Why this project is used

It was intended to let Kubernetes Cluster API manage a Baidu Cloud cluster declaratively, mapping Cluster and Machine provider specifications into Baidu CCE configuration and BCC virtual-machine operations.

## Core features

- **Cluster API provider configuration types:** Defines CCEClusterProviderConfig and CCEMachineProviderConfig structures for cluster name/CIDR/VPC/region and machine role, image, CPU, memory, password and related instance parameters.
- **Machine creation against Baidu BCC:** The machine actuator creates BCC instances using Baidu Cloud SDK clients, stores instance identifiers/role annotations and retrieves a kubeadm token for bootstrap.
- **Master/worker bootstrap scripts:** The post-create path chooses master or node startup scripts, substitutes Kubernetes versions, service/pod CIDRs, public IP, instance ID, cluster token and master IP, then executes the script over SSH.
- **Machine deletion and existence checks:** The provider removes a Kubernetes Node and calls the BCC API to delete the associated VM; it also looks up instance existence from stored machine annotations.
- **Cluster API manager and CRDs:** The README describes a manager/controller binary and installation of Cluster, Machine, MachineSet and MachineDeployment CRDs before starting the provider manager.
- **Sample Cluster and MachineDeployment manifests:** The repository includes example Cluster and master/worker MachineDeployment resources using `cluster.k8s.io/v1alpha1` and Baidu CCE provider config types.
- **Baidu Cloud compute and network integrations:** Source imports Baidu Cloud SDK BCC and CCE-related clients to create VM infrastructure and assemble bootstrap configuration.

## Technology stack

- Languages: Go, Shell bootstrap scripts, YAML Kubernetes CRDs/manifests
- Frameworks/libraries: Kubernetes Cluster API v1alpha1; controller-runtime; Baidu Cloud SDK for Go; BCC compute APIs; CCE Kubernetes service APIs
- Dependencies: github.com/baidu/baiducloud-sdk-go, sigs.k8s.io/cluster-api (historical v1alpha1), sigs.k8s.io/controller-runtime, github.com/golang/glog, Glide dependency manifest
- Build/package tools: Glide (`glide install --strip-vendor`); Go build; Kubernetes CRD YAML; Docker/Helm deployment was described as future work in README
- Runtimes: Go toolchain compatible with the historical Glide-based dependency tree; Kubernetes cluster API manager
- Databases/storage: Not established / not applicable
- Infrastructure: Baidu Cloud BCC virtual machines; Baidu Cloud CCE; Kubernetes API server; SSH bootstrap using admin credentials
- Platforms: Historical Kubernetes Cluster API v1alpha1 environment; Baidu Cloud CCE/BCC

## Setup and usage

- The README describes a local Kubernetes cluster and kubeconfig prerequisite, plus kubectl and sshpass for its historical bootstrap flow.
- Install dependencies with `glide install --strip-vendor`, build the manager binary, configure Baidu access credentials and apply the Cluster/Machine/MachineSet/MachineDeployment CRDs before running the manager.
- Apply the sample Cluster and MachineDeployment manifests, which use the legacy `cluster.k8s.io/v1alpha1` API and Baidu-specific CCE provider config.
- The machine create path calls BCC to create VMs, then runs master/node bootstrap shell scripts over SSH using the stored administrator password.
- The implementation contains incomplete actuator behaviour: Cluster Reconcile/Delete are no-ops, Machine Update returns nil without updating the VM, GetIP returns an empty string, and nodeIfExists is a stub. The README itself describes Dockerization/Helm deployment as future work.
- README, glide.yaml, Cluster/Machine provider config types, clusteractuator.go and machineactuator.go were inspected; no Baidu credentials were used, no VM or cluster was created/deleted and no bootstrap script was executed.

## Limitations and caveats

- This is a historical prototype targeting Cluster API `v1alpha1`, not a maintained provider for current Cluster API releases. The README uses Kubernetes versions around 1.12.3 and Glide rather than modern Go modules.
- Cluster actuator Reconcile/Delete do nothing; Machine Update, GetIP and nodeIfExists contain no-op/TODO implementations. The provider is therefore incomplete and should not be treated as production-ready.
- The sample manifest contains an administrator password in plain text, and GetKubeConfig hard-codes `testpw123!` in the SSH command path. This is unsafe credential handling; the code should not be used with real credentials or hosts.
- The machine create flow performs SSH bootstrap against the created public IP and depends on password authentication and sshpass; firewall, network reachability and credentials are operational prerequisites.
- The README says Dockerization and Helm charts are future work, so the documented deployment is a direct manager binary rather than a complete packaged provider installation.
- No build, CRD deployment, cloud API call, VM lifecycle, SSH connection, kubeadm bootstrap or Kubernetes reconciliation test was performed.

## Evidence and provenance

- Upstream README: https://github.com/baidu/cluster-api-provider-baiducloud/blob/master/README.md
- README blob SHA recorded in catalogue evidence: `f659363f22b20595b4965636c64fe82ac9e8ea48`
- Primary manifest/build resources inspected: glide.yaml, config/crds/cluster.yaml, config/crds/machine.yaml, config/samples/cluster.yaml
- Selected implementation files inspected: README.md, glide.yaml, pkg/cloud/baiducloud/clusteractuator.go, pkg/cloud/baiducloud/machineactuator.go, pkg/apis/cceproviderconfig/v1alpha1/cceclusterproviderconfig_types.go, pkg/apis/cceproviderconfig/v1alpha1/ccemachineproviderconfig_types.go, config/crds/cluster.yaml, config/samples/machinedeployments.yaml
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual README/manifest/selected-source review, not an exhaustive source-code, build, test, security, deployment or performance audit.
