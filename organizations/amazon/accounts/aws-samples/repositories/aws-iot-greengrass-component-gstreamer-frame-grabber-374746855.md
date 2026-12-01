# aws-samples/aws-iot-greengrass-component-gstreamer-frame-grabber

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-iot-greengrass-component-gstreamer-frame-grabber](https://github.com/aws-samples/aws-iot-greengrass-component-gstreamer-frame-grabber)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-iot-greengrass-component-gstreamer-frame-grabber/blob/main/README.md)
- README blob SHA: 69ca42ec310e802897097a0c382a2e7e805d5e09
- README bytes captured: 17953
- README truncated at capture limit: False
- Repository ID: 374746855
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T18:15:15+00:00

### Short excerpt (up to 300 words)

> export gg_group=ggc_group uname -m **Select one

### README headings

- AWS IoT Greengrass V2 Component using Docker to run GStreamer to grab frames from an RTSP Stream
- output for a Raspberry Pi 4:
- x86 Mac
- i7 Ubuntu
- grab just the machine architecture with
- Part 1 - RTSP Stream to Still in a Docker Container
- Build the Docker image
- example
- docker build --rm -t gst .
- Test the Docker Image
- create the mount point for the volume
- adding the -d flag will detach the container's output
- stop it with docker stop, but get the running name first with docker container ls
- or force the name when starting the container with the `--name=<name>` option as shown
- Since we made /tmp/data world writable, we don't need to map the docker user,
- but could add back with `--user "$(id -u):$(id -g)"` on command line
- modify as needed if you changed the output location
- launch the container in interactive mode
- extract current frame from a stream until Ctrl-C cancels
- capture the stream to a file until Ctrl-C cancels
- change the IP number as needed for your RTSP source
- no rtspsrc?
- (Optional) Step 3. Use a RAM disk for the images
- Step 4. Prep system for Greengrass to run the container
- or other user you may have configured when installing Greengrass V2
- used in #2, below
- or other directory you may have decided to use
- Part 2. Build the Greengrass Component
- keeping a local copy of artifacts is generally helpful
- example

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: or other user you may have configured when installing Greengrass V2

> export gg_group=ggc_group

### Architecture and design: grab just the machine architecture with

> uname -m **Select one

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Dockerfile | 2,137 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 5
- Last updated: 2026-01-22T00:47:40Z
- Last pushed: 2021-10-27T18:36:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-iot-greengrass-component-gstreamer-frame-grabber)
- [README](https://github.com/aws-samples/aws-iot-greengrass-component-gstreamer-frame-grabber/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-iot-greengrass-component-gstreamer-frame-grabber/issues)
- [Releases](https://github.com/aws-samples/aws-iot-greengrass-component-gstreamer-frame-grabber/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
