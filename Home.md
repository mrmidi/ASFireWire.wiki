# ASFireWire wiki

ASFireWire rebuilds FireWire (IEEE 1394) support removed in macOS Tahoe (26), using
DriverKit for controllers, audio, and SBP-2/SCSI devices.

ASFireWire stays free and open source so more people can keep useful hardware running.
[Support the work behind it](https://www.asfw.net/support/).

## Users and hardware testers

| I want to… | Resource |
| --- | --- |
| Download and install the hosted build | [Website installation guide](https://www.asfw.net/install/) · [Installing](https://github.com/mrmidi/ASFireWire/wiki/Installing) |
| Check hardware and tested configurations | [Device Compatibility](https://github.com/mrmidi/ASFireWire/wiki/Device-Compatibility) |
| Investigate a failure | [Troubleshooting](https://github.com/mrmidi/ASFireWire/wiki/Troubleshooting) |
| Send a useful hardware result or bug report | [Reporting Issues](https://github.com/mrmidi/ASFireWire/wiki/Reporting-Issues) |
| Export diagnostics and logs | [Logging](https://github.com/mrmidi/ASFireWire/wiki/Logging) |
| Support independent development | [GitHub Sponsors](https://github.com/sponsors/mrmidi) · [Buy Me a Coffee](https://buymeacoffee.com/mistermidi) |

## Developers

| Topic | Resource |
| --- | --- |
| Start contributing | [Development](https://github.com/mrmidi/ASFireWire/wiki/Development) · [CONTRIBUTING.md](https://github.com/mrmidi/ASFireWire/blob/main/CONTRIBUTING.md) |
| Build, sign, and run tests | [Building and Signing](https://github.com/mrmidi/ASFireWire/wiki/Building-and-Signing) |
| System architecture and boundaries | [Architecture Overview](https://github.com/mrmidi/ASFireWire/wiki/Architecture-Overview) |
| Protocol background and historical references | [FireWire Fundamentals](https://github.com/mrmidi/ASFireWire/wiki/FireWire-Fundamentals) |
| Audio configuration and semantic concepts | [Audio Semantics](https://github.com/mrmidi/ASFireWire/wiki/Audio-Semantics) |
| Release history | [CHANGELOG.md](https://github.com/mrmidi/ASFireWire/blob/main/CHANGELOG.md) |

The website owns hosted-release download and installation details. This wiki owns
public technical explanations and detailed compatibility evidence. Version-dependent
implementation contracts live alongside source. `documentation/fixtures/` retains
hardware captures and test evidence. Historical wiki notes are not current API promises.

Compatibility results identify the tested build where known. An old successful test
is useful history, but does not independently validate today's release or every mode.
Keep contributor attribution, evidence links, and negative reports when updating rows.
