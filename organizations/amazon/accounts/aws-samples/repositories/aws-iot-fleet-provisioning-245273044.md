# aws-samples/aws-iot-fleet-provisioning

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-iot-fleet-provisioning](https://github.com/aws-samples/aws-iot-fleet-provisioning)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/aws-iot-fleet-provisioning/blob/master/README.md)
- README blob SHA: 0cea1e9ac25a1fdad3376cb487f00f214c7fbaf8
- README bytes captured: 13862
- README truncated at capture limit: False
- Repository ID: 245273044
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Edge Reference Client to demonstrate emerging functionality to manage fleet provisioning for IoTCore.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T18:07:15+00:00

### Short excerpt (up to 300 words)

> Intended to be compatible

### README headings

- Device Fleet Provisioning with AWS IoTCore
- Dependencies of the solution
- On the AWS Console:
- Create a common bootstrap certificate.
- Create Provisioning Template / Attach Policies
- On the Edge device
- Basic python hygiene
- Solution setup
- Run solution (may need to use *sudo* if storing certificates in a protected dir)
- CONNECTING WITH PROVISIONING CLAIM CERT #####
- SUCCESS. SAVING KEYS TO DEVICE! #####
- CREATING THING ACTIVATING CERT #####
- CERT ACTIVATED AND THING birth_1234567-abcde-fghij-klmno-1234567abc-TLS350 CREATED #####
- CONNECTING WITH OFFICIAL CERT #####
- ACTIVATED AND TESTED CREDENTIALS (xxxxxxxxxx-private.pem.key, xxxxxxxxxx-certificate.pem.crt). #####
- FILES SAVED TO PATH/TO/YOUR/CERTS #####
- See below for examples of necessary artifacts as part of this solution:
- Sample "birth_policy" applied to a bootstrap certificate with permissions limited only to provisioning api's.
- Sample Policy for fully provisioned devices - aptly named 'full_citizen_role'
- Sample provisioning hook where you validate the request before activating a certificate
- Sample provisioning template JSON
- Sample Cert Rotation Provisioning Template. Used to activate a new AWS IoT Certificate, and update the cert_issuance attribute in the registry.
- Sample AWS Lambda function used as a provisioning hook for cert rotation requests.
- Sample Lambda used by Cloudwatch as a monitoring agent to notify devices when they're due for a cert rotation
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Dependencies of the solution

> Intended to be compatible

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C# | 26,201 |
| Python | 19,587 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: asyncio, awsiotsdk, pyfiglet
- dotnet-core/AWS.IoT.FleetProvisioning.sln (capture: captured)
- dotnet-core/AWS.IoT.FleetProvisioning/AWS.IoT.FleetProvisioning.csproj (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 44
- Forks at capture: 29
- Last updated: 2026-04-19T19:20:46Z
- Last pushed: 2022-12-08T11:03:44Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-iot-fleet-provisioning)
- [README](https://github.com/aws-samples/aws-iot-fleet-provisioning/blob/master/README.md)
- [Issues](https://github.com/aws-samples/aws-iot-fleet-provisioning/issues)
- [Releases](https://github.com/aws-samples/aws-iot-fleet-provisioning/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
