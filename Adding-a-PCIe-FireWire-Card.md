# Adding a PCIe FireWire card

Match rules below describe current local `main`; inspect the exact source/build you
are testing. They determine whether a driver can attach, not whether a chipset works.

## Current personalities

[`ASFWDriver/Info.plist`](https://github.com/mrmidi/ASFireWire/blob/main/ASFWDriver/Info.plist)
contains two different controller matching rules:

| Personality | Current rule | Meaning |
| --- | --- | --- |
| `ASFWDriverService` | `IOPCIPrimaryMatch = 0x000011c1&0x0000FFFF`, `IOPCIClassMatch = 0x0c001000&0xffffff00` | Agere/Lucent vendor plus FireWire OHCI class, not exactly one device ID |
| `ASFWSCSIControllerService` | `IOPCIMatch = 0x590111c1` | FW643 specifically for the SCSI HBA |

Both personalities set `IOPCITunnelCompatible`. Broader main-service matching does
not broaden HBA matching or prove non-FW643 compatibility. Other PCI vendors do not
match these current rules automatically. Earlier builds used narrower rules.

## Collect your controller identity

```bash
system_profiler SPPCIDataType
```

Report the full controller block, vendor/device IDs, card make/model/chipset, Mac
model/architecture, macOS version/build, and whether it is in a PCIe slot or a
Thunderbolt-to-PCIe enclosure. Include the adapter/cable chain and exact ASFW build.
“Driver Installed: No” can be useful matching evidence before the driver starts.

A PCI ID uses the device ID in the high half and vendor ID in the low half: vendor
`0x104c`, device `0x8024` produces `0x8024104c`. This example is not a supported-card claim.

## Discuss matching changes before testing

[Open a hardware issue](https://github.com/mrmidi/ASFireWire/issues/new/choose) with those
facts. Changing the main personality and changing the HBA are separate decisions;
do not blindly append an ID to two keys using an obsolete recipe. Signed-release
entitlements/profiles may constrain matching too, so source edits alone are not proof
that a hosted distribution will load on the card.

For an agreed local experiment, use [[Building and Signing|Building-and-Signing]].
A successful match is the beginning of OHCI/controller testing. Report bring-up,
topology, transactions, physical audio or storage behavior, and unsupported cases.
Do not infer complete support from an activated extension.

## Capture startup evidence

Use **System Logs → Export Logs** in ASFW, or:

```bash
/usr/bin/log show --last 5m --info --debug --style compact \
  --predicate 'eventMessage CONTAINS "[Controller]" OR eventMessage CONTAINS "LogConfig initialized"'
```

A nonmatched controller has no instance startup logs. A matched service with no
successful initialization may instead have failed or crashed: inspect system/crash
logs before treating silence as just a matching issue. See [[Logging]] and
[[Reporting Issues|Reporting-Issues]].
