# siemens/ansible-collection-hardening

- Catalogue company: Siemens catalogue repository association
- GitHub account: [siemens](https://github.com/siemens)
- Repository: https://github.com/siemens/ansible-collection-hardening
- Default branch inspected: master
- Repository ID: 403624380
- License / content licence: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary manifests and selected implementation/documentation files inspected; no builds, tests, application runs, cloud calls, cluster deployments or host changes executed.
- Confidence: high for documented purpose/features; medium for compatibility and stack interpretation.

## Project purpose

This repository is a Siemens-account fork/mirror of the `devsec.hardening` Ansible Collection maintained by dev-sec. The collection applies configurable security hardening to Linux operating systems, OpenSSH, Nginx and MySQL/MariaDB through reusable Ansible roles.

## Why this project is used

Infrastructure and platform teams use the collection in Ansible playbooks to apply baseline OS, SSH, web-server and database hardening settings consistently across supported hosts and services.

## Core features

- **Linux OS baseline hardening:** The `os_hardening` role configures PAM/password policy, auditd, umask, file and directory permissions, kernel sysctl values, SELinux, SUID/SGID bits, secure TTYs, filesystem restrictions and removal of selected legacy packages.
- **SSH client/server hardening:** The `ssh_hardening` role manages ssh/sshd settings such as root login, password authentication, public-key authentication, forwarding, allowed users/groups, session limits, ciphers/options and SFTP/chroot behaviour.
- **Nginx configuration hardening:** The `nginx_hardening` role sets security-oriented Nginx defaults for headers, request-body limits, timeouts, buffers, TLS/DH parameters and configuration-file paths.
- **MySQL/MariaDB hardening:** The `mysql_hardening` role secures configuration file permissions, removes anonymous users/test databases and tightens server options such as local infile, secure-file-priv, symbolic links and remote root access.
- **Baseline alignment:** The README maps the roles to DevSec Linux, SSH, Nginx and MySQL Inspec baseline projects.
- **Role variable customization:** Each role exposes Ansible variables for enabling/disabling specific hardening settings and adjusting platform/service policy.
- **Collection packaging:** The Galaxy metadata declares namespace `devsec`, collection name `hardening`, version 9.0.1 in this fork snapshot and dependencies on ansible.posix, community.crypto, community.general and ansible.mysql.
- **Platform-aware role support:** The README lists supported families/versions including EL, Ubuntu, Debian, Amazon Linux, Arch, Fedora, SUSE and selected BSD/SmartOS targets, with role-specific support differences.

## Technology stack

- Languages: YAML, Jinja2/Ansible templates
- Frameworks/libraries: Ansible Core; Ansible Galaxy collection format; DevSec baseline policy alignment
- Dependencies: ansible.posix >=1.0.0, community.crypto >=1.0.0, community.general >=1.0.0, ansible.mysql >=1.3.0, ansible-core 2.16.5 in development requirements
- Build/package tools: Ansible Galaxy collection packaging; galaxy.yml; Molecule; molecule-plugins[docker]; yamllint; ansible-lint; flake8
- Runtimes: Ansible >=2.9.10 per README; current collection/fork compatibility should be checked against the installed Ansible Core release
- Databases/storage: MySQL/MariaDB service configuration target; collection itself does not provide a database
- Infrastructure: Linux/Unix host configuration over Ansible connections; SSH server/client; Nginx; MySQL/MariaDB
- Platforms: Linux families listed in README; role support varies by OS/version; Selected BSD platforms are covered by SSH-hardening role; not every role supports every OS

## Setup and usage

- Install the collection from Ansible Galaxy with `ansible-galaxy collection install devsec.hardening` or use the Siemens-account mirror's current source as required by the deployment process.
- Add roles such as `devsec.hardening.os_hardening`, `devsec.hardening.ssh_hardening`, `devsec.hardening.nginx_hardening` and `devsec.hardening.mysql_hardening` to an Ansible playbook and override role variables for local policy.
- Install the collection dependencies declared in galaxy.yml: ansible.posix, community.crypto, community.general and ansible.mysql.
- Review OS/service-specific variables and the README's limitations before applying to production. The SSH role disables root login by default; ensure a tested sudo-capable administrator account exists before applying it.
- The README, galaxy.yml, requirements.txt, Linux/SSH/MySQL/Nginx role READMEs and selected OS/SSH defaults/tasks files were inspected; no Ansible playbook was executed and no host was modified.

## Limitations and caveats

- This repository is a fork/mirror under the Siemens GitHub account, but the upstream Galaxy namespace is `devsec`, the collection metadata names `dev-sec` authors, and the repository metadata points to `dev-sec/ansible-collection-hardening`; the dossier does not claim Siemens authorship or maintenance.
- The README states that the collection does not update operating-system packages or install security patches; hardening is not a substitute for patch management, vulnerability scanning or a complete security program.
- The README marks Apache and Windows hardening roles as in progress/not working in this collection; do not treat them as supported active roles.
- The SSH role disables root login and may disable SFTP; administrators need a working sudo-capable alternate account and may need SCP configuration for Ansible file transfers.
- OS/kernel settings and filesystem restrictions can disrupt containers or application workloads; for Docker/Kubernetes the README notes that IPv4 forwarding may need an explicit override.
- Compatibility varies by distribution/version and by role; validate the exact target family and service version before production rollout.
- No playbook execution, VM hardening, SSH connection test, Nginx/MySQL change or compliance baseline scan was performed.

## Evidence and provenance

- Upstream README: https://github.com/siemens/ansible-collection-hardening/blob/master/README.md
- README blob SHA recorded in catalogue evidence: `ebade98e85b7cd1195fc47f97c1275b1020abf52`
- Build/package metadata inspected: galaxy.yml, requirements.txt
- Selected source/documentation files inspected: README.md, galaxy.yml, requirements.txt, roles/os_hardening/README.md, roles/os_hardening/defaults/main.yml, roles/os_hardening/tasks/main.yml, roles/ssh_hardening/README.md, roles/ssh_hardening/defaults/main.yml, roles/mysql_hardening/README.md, roles/nginx_hardening/README.md
- Company/account mapping: verified in `config/company_accounts.csv`; special licensing and authorship caveats are described above.
- This is a manual README/manifest/selected-source review, not an exhaustive source-code, build, test, security, deployment or performance audit.
