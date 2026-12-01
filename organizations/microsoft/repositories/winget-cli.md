# WinGet CLI — Windows Package Manager Client

- **Company association:** Microsoft
- **Upstream:** [microsoft/winget-cli](https://github.com/microsoft/winget-cli)
- **Default branch inspected:** `master`
- **Review status:** Manual README and Visual C++ project-file review
- **License:** MIT
- **Evidence:** [README](https://github.com/microsoft/winget-cli/blob/master/README.md) · [Core project file](https://github.com/microsoft/winget-cli/blob/master/src/AppInstallerCLICore/AppInstallerCLICore.vcxproj)

## What the repository is about

WinGet is the Windows Package Manager client. This repository contains the command-line interface, PowerShell integration and COM API used to search, install, list and update software packages on supported Windows systems.

The README says the client has two default sources: Microsoft Store (the `msstore` source) and the community `winget` package repository. Group Policy can modify configured sources.

## Why users and administrators use it

WinGet provides a scriptable and repeatable way to discover and install applications on Windows. It can be used interactively by an individual user or incorporated into workstation setup, IT automation and software-maintenance scripts.

## Core features documented upstream

1. **Package search:** find a package by query using the CLI or PowerShell module.
2. **Package installation:** install packages by identifier, subject to installer and elevation requirements.
3. **Installed-package inventory:** list packages installed and recognized by the package manager.
4. **Package updates:** update a package by identifier.
5. **PowerShell integration:** the Microsoft.WinGet.Client module provides cmdlets such as `Find-WinGetPackage`, `Install-WinGetPackage`, `Get-WinGetPackage`, `Update-WinGetPackage` and `Repair-WinGetPackageManager`.
6. **Development releases and experimental features:** the README documents insider builds, release downloads and the `winget features` command.
7. **Multiple package sources:** default Store and community repository sources, with policy-controlled configuration.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Core implementation | C++ project files are present; inspected project is a Visual C++ static-library project |
| Windows platform integration | Windows SDK; inspected project declares Windows target platform 10.0.26100.0 and minimum 10.0.17763.0 |
| C++/WinRT | The inspected project imports Microsoft.Windows.CppWinRT build props |
| User interfaces | WinGet CLI, PowerShell module and COM API |
| Distribution | Microsoft Store App Installer package and GitHub development releases |
| Package sources | Microsoft Store (`msstore`) and the WinGet community repository (`winget`) |

The source tree includes other languages and project components, but this brief only lists the implementation details directly checked in the README and core Visual C++ project file.

## Supported systems and caveats

The README currently requires Windows 10 version 1809/build 17763 or Windows 11, or Windows Server 2025 and later. It describes Windows Server 2019/2022 as experimental and unsupported, and states the client cannot run on Windows Server Core or Windows versions before Windows 10 1809.

Installer behavior may differ depending on whether WinGet is run elevated. The README warns administrators to use care because running an elevated shell suppresses some elevation prompts; package installers should only be trusted when their sources and publishers have been checked.

## Practical fit

WinGet is suitable for Windows software installation, workstation bootstrap scripts, developer environment setup and fleet-management workflows. Enterprise deployments should define allowed package sources, policy and elevation controls rather than relying on defaults.

## Review boundary

This brief is based on the upstream README and one core Visual C++ project file. No Windows build, installer execution or package-source operation was performed.

## Upstream references

- [Repository](https://github.com/microsoft/winget-cli)
- [README](https://github.com/microsoft/winget-cli/blob/master/README.md)
- [PowerShell module](https://www.powershellgallery.com/packages/Microsoft.WinGet.Client)
- [WinGet community repository](https://github.com/microsoft/winget-pkgs)
