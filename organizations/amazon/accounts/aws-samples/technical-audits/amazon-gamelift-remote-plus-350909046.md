# aws-samples/amazon-gamelift-remote-plus

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-gamelift-remote-plus
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:38:36+00:00

## Project purpose

Users of Amazon GameLift have from time to time requested help accessing fleet instances using Secure Shell (SSH) for fleets running Linux, and Remote Desktop Protocol (RDP) for fleets running Windows. Performing these operations manually each time is laborious, so this tool turns these remote connections into a couple of clicks. More details are given about the features in the Features section below.

## Why this project is used

Users of Amazon GameLift have from time to time requested help accessing fleet instances using Secure Shell (SSH) for fleets running Linux, and Remote Desktop Protocol (RDP) for fleets running Windows. Performing these operations manually each time is laborious, so this tool turns these remote connections into a couple of clicks. More details are given about the features in the Features section below.

## Core features

- Users can select a region and see all the fleets in the region. Fleets are shown with their fleet id, name, and status.: Users can select a region and see all the fleets in the region. Fleets are shown with their fleet id, name, and status.
  - Evidence: README.md#Features
- Selecting a fleet permits the user one-click access to the fleet in the AWS console, using the 'View in Console' button.: Selecting a fleet permits the user one-click access to the fleet in the AWS console, using the 'View in Console' button.
  - Evidence: README.md#Features
- Selecting a fleet permits the user one-click deletion of the fleet, using the 'Delete Fleet' button. The 'Delete Fleet' button is greyed out initially, and may : Selecting a fleet permits the user one-click deletion of the fleet, using the 'Delete Fleet' button. The 'Delete Fleet' button is greyed out initially, and may be enabled by means of a setting in the Settings window.
  - Evidence: README.md#Features
- Selecting a fleet permits opening of a scaling window. The scaling window enables the minimum, desired and maximum number of instances to be set easily using a : Selecting a fleet permits opening of a scaling window. The scaling window enables the minimum, desired and maximum number of instances to be set easily using a slider control.
  - Evidence: README.md#Features
- When a fleet is selected, the current scaling parameters (min, max, desired, idle, active), and a list of instances in the fleet is shown. Fleet instances are s: When a fleet is selected, the current scaling parameters (min, max, desired, idle, active), and a list of instances in the fleet is shown. Fleet instances are shown with their instance id, IP address, and status.
  - Evidence: README.md#Features
- Selecting a fleet instance permits the user one-click connection to the fleet instance. If necessary, PuTTY is downloaded and installed, the correct ports are o: Selecting a fleet instance permits the user one-click connection to the fleet instance. If necessary, PuTTY is downloaded and installed, the correct ports are opened on the fleet instance to the user's local machine, access credentials are obtained for the instance from GameLift API, the credentials are converted into a usable format, and the correct tool is opened to provide remote access to the instance. This saves users a lot of time over using the command line.
  - Evidence: README.md#Features
- A setting is provided to open an additional remote debugging port on the fleet if enabled. Check the box and type in a port number. When connecting to an instan: A setting is provided to open an additional remote debugging port on the fleet if enabled. Check the box and type in a port number. When connecting to an instance, the port specified will be opened, as well as port 22 (for connecting to Linux instances with SSH) or port 3389 (for connecting to Windows instances with Remote Desktop).
  - Evidence: README.md#Features
- A setting is provided to provide a custom CIDR to open ports for, in the event that a proxy or VPN is in use, for example.: A setting is provided to provide a custom CIDR to open ports for, in the event that a proxy or VPN is in use, for example.
  - Evidence: README.md#Features
- Aliases in the region may also be shown in a simple drop down list by clicking on it.: Aliases in the region may also be shown in a simple drop down list by clicking on it.
  - Evidence: README.md#Features
- Selecting an alias permits the user one-click access to the alias in the AWS console, using the 'View in Console' button.: Selecting an alias permits the user one-click access to the alias in the AWS console, using the 'View in Console' button.
  - Evidence: README.md#Features
- Selecting an alias permits the user one-click deletion of the alias, using the 'Delete Alias' button. The 'Delete Alias' button is greyed out initially, and may: Selecting an alias permits the user one-click deletion of the alias, using the 'Delete Alias' button. The 'Delete Alias' button is greyed out initially, and may be enabled by means of a setting in the Settings window.
  - Evidence: README.md#Features
- Builds in the region may also be shown in a simple drop down list by clicking on it.: Builds in the region may also be shown in a simple drop down list by clicking on it.
  - Evidence: README.md#Features
- Selecting a build permits the user one-click access to the build in the AWS console, using the 'View in Console' button. The user is also permitted one-click ac: Selecting a build permits the user one-click access to the build in the AWS console, using the 'View in Console' button. The user is also permitted one-click access to create a fleet from the build in the AWS console, using the 'Create Fleet' button.
  - Evidence: README.md#Features
- Selecting a build permits the user one-click deletion of the build, using the 'Delete Build' button. The 'Delete Alias' button is greyed out initially, and may : Selecting a build permits the user one-click deletion of the build, using the 'Delete Build' button. The 'Delete Alias' button is greyed out initially, and may be enabled by means of a setting in the Settings window.
  - Evidence: README.md#Features
- When closing the application, the user is offered the option to close any ports on any fleets that were opened by the utility.: When closing the application, the user is offered the option to close any ports on any fleets that were opened by the utility.
  - Evidence: README.md#Features

## Technology stack

- Languages: C++, C#, C, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/App.xaml.cs, src/KeyConvert/AssemblyInfo.cpp, src/KeyConvert/CLR.cpp, src/KeyConvert/CLR.h

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-gamelift-remote-plus/blob/main/README.md
- README SHA: ed7b27b95420bfd8de8f0c51e13e8f55e33d5274
- Manifests: none
- Sampled source files: src/App.xaml.cs, src/KeyConvert/AssemblyInfo.cpp, src/KeyConvert/CLR.cpp, src/KeyConvert/CLR.h
- Git tree state: captured
- Evidence fingerprint: 9e29808d161600277ce99c8d0e981ff1198141a8fc965857b76d5bba117f89d6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
