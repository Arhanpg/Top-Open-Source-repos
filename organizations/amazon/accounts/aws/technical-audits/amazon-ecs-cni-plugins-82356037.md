# aws/amazon-ecs-cni-plugins

- Company: Amazon Web Services
- GitHub account: [aws](https://github.com/aws)
- Repository: https://github.com/aws/amazon-ecs-cni-plugins
- Default branch inspected: master
- Repository ID: 82356037
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/package metadata and selected implementation/documentation files inspected; no builds, tests, host/network changes, EC2 API calls, task launches or deployment executed.
- Confidence: high for documented features and selected source behaviour; medium for environment compatibility.

## Project purpose

Amazon ECS CNI Plugins is a Go implementation of Container Network Interface (CNI) plugins used by the ECS Agent to configure networking for containers and tasks on Linux ECS container instances.

## Why this project is used

ECS uses these plugins to attach task network interfaces, configure container network namespaces, create bridge/veth connectivity and allocate IPv4/IPv6 addresses and routes, including the routes required to access ECS task credentials and metadata endpoints.

## Core features

- **ENI attachment and namespace setup:** The `ecs-eni` plugin configures a container network namespace with an Elastic Network Interface, MAC address and IPv4/IPv6 addresses, and starts dhclient to renew address leases.
- **Metadata route isolation:** The ENI plugin supports blocking the route to the instance metadata service inside a task network namespace, reducing unintended access to host instance metadata when configured.
- **Bridge and veth construction:** The `ecs-bridge` plugin creates/uses a host bridge and a veth pair connecting that bridge to a container network namespace.
- **Credential endpoint reachability:** Bridge routes are configurable to provide access to the ECS Agent credentials endpoint from tasks while keeping traffic scoped to the intended bridge path.
- **IPv4 and IPv6 IP address management:** The `ecs-ipam` plugin allocates or accepts configured IPv4/IPv6 addresses, gateways and routes, supports IPv4-only/IPv6-only/dual-stack modes and tracks allocations in a local BoltDB store.
- **CNI ADD/DEL lifecycle:** Each plugin implements CNI command handling so the ECS Agent/runtime can add and delete network configuration as task containers are created and removed.
- **Route, MTU and DHCP configuration:** Plugin configuration supports interface names, MTU, gateway/routes, ENI IDs/MACs, DHCP lease paths and optional interface stay-down behaviour.
- **Privileged end-to-end testing:** The README requires root privileges and, for ENI tests, an EC2 instance with IAM permissions to create/describe/attach/detach/delete network interfaces and enough ENI capacity.

## Technology stack

- Languages: Go, C, Shell, JSON/YAML CNI configuration
- Frameworks/libraries: CNI specification/plugin skeleton; Linux network namespace APIs; vishvananda/netlink; AWS EC2 ENI APIs
- Dependencies: github.com/containernetworking/cni, github.com/vishvananda/netlink, github.com/aws/aws-sdk-go, go.etcd.io/bbolt, Docker/libkv BoltDB store, logrus and supporting Go packages
- Build/package tools: Go modules (go.mod); Make; Go build/release scripts; Docker-based and privileged EC2 end-to-end test targets
- Runtimes: Go toolchain declared in go.mod; Linux kernel network namespaces, bridge/veth and routing support; dhclient for ENI address lease renewal
- Databases/storage: BoltDB local IPAM allocation database
- Infrastructure: Amazon EC2 network interfaces; EC2 instance IAM role with ENI permissions for ENI plugin tests; ECS Agent task credentials endpoint; Linux bridge/veth and container network namespaces
- Platforms: Linux ECS container instances; IPv4-only, IPv6-only and dual-stack task networks

## Setup and usage

- Build the plugin binaries using the repository Makefile/Go build tooling and install them in the CNI plugin directory used by the ECS Agent/runtime.
- Configure the ENI plugin with the ENI ID, primary IPv4 address, MAC address and optional IPv6 address; set the CNI_COMMAND, CNI_PATH and CNI_IFNAME environment variables for ADD/DEL operations.
- Configure ecs-bridge with a bridge name, MTU and an ecs-ipam configuration. ecs-ipam accepts IPv4/IPv6 subnet, address, gateway and route values and stores allocations in BoltDB.
- For ENI end-to-end tests, use an EC2 instance with an IAM role permitting ec2:DescribeSecurityGroups, CreateNetworkInterface, DescribeNetworkInterfaces, DeleteNetworkInterface, AttachNetworkInterface and DetachNetworkInterface, and run the test as root.
- The ENI plugin can block the instance metadata route inside task namespaces; confirm this setting and route configuration against the ECS task credential/metadata design before deployment.
- README, go.mod, ENI/bridge/IPAM plugin READMEs, ENI/bridge/IPAM implementation sources and Makefile were inspected; no plugin build, privileged namespace operation, ENI attachment, DHCP lease renewal or ECS task network test was run.

## Limitations and caveats

- These are privileged Linux CNI plugins; they manipulate network namespaces, interfaces, bridge devices, routes and DHCP processes and must be installed and invoked by a trusted container runtime/agent.
- ENI attachment requires appropriate EC2 IAM permissions, instance ENI capacity, valid subnet/security-group configuration and compatible instance types; the plugin cannot exceed EC2 per-instance ENI limits.
- Blocking instance metadata access and allowing ECS task credentials endpoint access are security-sensitive network-policy decisions; incorrect routes can expose host metadata or prevent tasks from retrieving scoped credentials.
- IPAM persistence depends on the configured BoltDB path and file permissions; stale allocation state or incorrect ADD/DEL lifecycles may leave addresses/routes inconsistent.
- IPv6 and dual-stack behaviours depend on the VPC/subnet, ENI configuration, DHCP and host kernel networking support.
- No Go build, network namespace changes, EC2 API request, ENI attachment, DHCP operation, task connectivity test or privileged end-to-end test was performed.

## Evidence and provenance

- Upstream README: https://github.com/aws/amazon-ecs-cni-plugins/blob/master/README.md
- README blob SHA recorded in catalogue evidence: `0b954440746a1621840e9824e0f4b60cb077c2f0`
- Build/package metadata inspected: go.mod, Makefile, plugins/eni/README.md, plugins/ecs-bridge/README.md, plugins/ipam/README.md
- Selected source/documentation files inspected: README.md, go.mod, plugins/eni/README.md, plugins/eni/engine, plugins/ecs-bridge/README.md, plugins/ecs-bridge/engine, plugins/ipam/README.md, plugins/ipam/ipstore, Makefile
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual README/manifest/selected-source review, not an exhaustive source-code, build, test, security, deployment or performance audit.
