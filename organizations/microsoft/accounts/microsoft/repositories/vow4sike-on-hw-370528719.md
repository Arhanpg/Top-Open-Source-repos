# microsoft/vOW4SIKE_on_HW

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/vOW4SIKE_on_HW](https://github.com/microsoft/vOW4SIKE_on_HW)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/vOW4SIKE_on_HW/blob/main/README.md)
- README blob SHA: 76e478c852d815d06dbdc519165cfb8ff69ee18c
- README bytes captured: 9009
- README truncated at capture limit: False
- Repository ID: 370528719
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Implementation of the parallel collision search algorithm vOW using hardware/software co-design to assess the classical security of the Supersingular Isogeny Key Encapsulation (SIKE) protocol.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:23:52+00:00

### Short excerpt (up to 300 words)

> The information below is This repository hosts a sudo apt-get install libtool

### README headings

- vOW4SIKE on Hardware - Parallel Collision Search for the Cryptanalysis of SIKE using hardware/software co-design
- File Organization
- Install Pre-requisites
- Get pre-compiled GCC
- Get OpenOCD version from SpinalHDL
- Install OpenOCD dependencies:
- Tools Versions
- Testing on FPGAs
- Step 1: Generate FPGA bitstream and program the FPGA
- Step 2: Open serial port connection to the Murax SoC on FPGA
- Assuming /dev/ttyUSB5 is the serial port
- If $USER is not in "dialout" group, need to use add sudo before minicom
- Step 3: Open jtag connection to Murax on FPGA
- Step 4: Connect GDB to load binary onto the Murax SoC on FPGA through Murax jtag interface
- Step 5: Verify outputs
- Other contributors
- References
- Contributing
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install Pre-requisites

> The information below is

### Architecture and design: vOW4SIKE on Hardware - Parallel Collision Search for the Cryptanalysis of SIKE using hardware/software co-design

> This repository hosts a

### Technology and requirements: Install OpenOCD dependencies:

> sudo apt-get install libtool

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C | 1,654,880 |
| Verilog | 940,027 |
| Assembly | 538,025 |
| Shell | 136,164 |
| Python | 75,770 |
| Sage | 75,352 |
| Makefile | 72,429 |
| Scala | 21,219 |
| Tcl | 13,935 |
| VHDL | 2,813 |
| Mathematica | 347 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- SIKE_sw/Makefile (capture: captured)
- platforms/AC701/Makefile (capture: captured)
- platforms/DE1-SoC/Makefile (capture: captured)
- platforms/Murax/Makefile (capture: captured)
- SIKE_sw/Visual Studio/SIDH/SIDH.sln (capture: captured)
- SIKE_vOW_hw-sw/ref_c/SIKE_vOW_software/Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 10
- Forks at capture: 5
- Last updated: 2026-10-03T21:42:30Z
- Last pushed: 2022-05-11T18:20:54Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/vOW4SIKE_on_HW)
- [README](https://github.com/microsoft/vOW4SIKE_on_HW/blob/main/README.md)
- [Issues](https://github.com/microsoft/vOW4SIKE_on_HW/issues)
- [Releases](https://github.com/microsoft/vOW4SIKE_on_HW/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
