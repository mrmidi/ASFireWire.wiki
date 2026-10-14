# ASFireWire wiki

ASFireWire rebuilds FireWire (IEEE 1394) support removed in macOS Tahoe (26), using
DriverKit for controllers, audio, and SBP-2/SCSI devices.

> [!WARNING]
> Experimental low-level driver software. The hosted signed and notarized builds run
> with SIP enabled, but can still crash macOS or cause a kernel panic. Use a test Mac.

## Users and hardware testers

| I want to… | Resource |
| --- | --- |
| Download and install the hosted build | [Website installation guide](https://www.asfw.net/install/) · [[Installing]] |
| Check hardware and tested configurations | [[Device Compatibility|Device-Compatibility]] |
| Investigate a failure | [[Troubleshooting]] |
| Send a useful hardware result or bug report | [[Reporting Issues|Reporting-Issues]] |
| Export diagnostics and logs | [[Logging]] |
| Understand host-controller matching | [[Adding a PCIe FireWire Card|Adding-a-PCIe-FireWire-Card]] |
| Support independent development | [GitHub Sponsors](https://github.com/sponsors/mrmidi) · [Buy Me a Coffee](https://buymeacoffee.com/mistermidi) |

## Developers

| Topic | Resource |
| --- | --- |
| Start contributing | [[Development]] · [CONTRIBUTING.md](https://github.com/mrmidi/ASFireWire/blob/main/CONTRIBUTING.md) |
| Build, sign, and run tests | [[Building and Signing|Building-and-Signing]] |
| System architecture and boundaries | [[Architecture Overview|Architecture-Overview]] |
| Protocol background and historical references | [[FireWire Fundamentals|FireWire-Fundamentals]] |
| Audio configuration and semantic concepts | [[Audio Semantics|Audio-Semantics]] |
| Release history | [CHANGELOG.md](https://github.com/mrmidi/ASFireWire/blob/main/CHANGELOG.md) |

The website owns hosted-release download and installation details. This wiki owns
public technical explanations and detailed compatibility evidence. Version-dependent
implementation contracts live alongside source. `documentation/fixtures/` retains
hardware captures and test evidence. Historical wiki notes are not current API promises.

Compatibility results identify the tested build where known. An old successful test
is useful history, but does not independently validate today's release or every mode.
Keep contributor attribution, evidence links, and negative reports when updating rows.
