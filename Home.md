# ASFireWire wiki

A DriverKit FireWire (IEEE 1394) driver for macOS, restoring functionality removed in
macOS Tahoe (26).

> [!WARNING]
> ASFireWire is **experimental**. Prebuilt releases are ad-hoc signed and not notarized,
> and require disabling SIP. Use a machine you are comfortable testing on.

## Start here

| I want to… | Page |
|---|---|
| Install a prebuilt release | **[[Installing]]** |
| Build and sign it myself | **[[Building and Signing\|Building-and-Signing]]** |
| Fix something that's broken | **[[Troubleshooting]]** |
| Report a bug properly | **[[Reporting Issues\|Reporting-Issues]]** |
| Collect and filter driver logs | **[[Logging]]** |
| See what hardware people got working | **[[Device Compatibility\|Device-Compatibility]]** |
| Get my PCIe FireWire card recognised | **[[Adding a PCIe FireWire card\|Adding-a-PCIe-FireWire-Card]]** |

## In the repository

| | |
|---|---|
| Download a build | [Releases](https://github.com/mrmidi/ASFireWire/releases) |
| What's supported in tree | [README § Hardware compatibility](https://github.com/mrmidi/ASFireWire/blob/main/README.md#hardware-compatibility) |
| How to collect logs | **[[Logging]]** · [README § Collecting logs](https://github.com/mrmidi/ASFireWire/blob/main/README.md#collecting-logs) |
| What changed | [CHANGELOG.md](https://github.com/mrmidi/ASFireWire/blob/main/CHANGELOG.md) |
| Architecture and internals | [CLAUDE.md](https://github.com/mrmidi/ASFireWire/blob/main/CLAUDE.md) · [DeepWiki](https://deepwiki.com/mrmidi/ASFireWire) |
| How the driver models audio hardware | **[[Audio semantics and hardware topology|Audio-Semantics]]** |

> [!NOTE]
> These pages describe the **latest release**. If you are running an older build and
> something doesn't match, check that tag's release notes.

## Contributing to this wiki

Edits are welcome — especially [[Device Compatibility|Device-Compatibility]] and
[[Troubleshooting]], which are only as good as the reports people add. If you hit a
problem and worked it out, please write down what you did.
