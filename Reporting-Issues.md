# Reporting issues and hardware results

[Open a hardware result or bug issue](https://github.com/mrmidi/ASFireWire/issues/new/choose)
or use the [website report form](https://www.asfw.net/test-device/). A failed test is
valuable. A successful test helps establish exactly which functionality was verified.
Code PRs are not the default route for hardware results.

## Include the setup and the actual result

- Exact device model, revision/chipset and firmware when known. Do not guess unknowns.
- Mac model, **Intel or Apple silicon**, and macOS version **and build**. Mention OCLP
  or other patched macOS installations.
- ASFW app version/build and **actual loaded driver** version/build; hosted signed,
  older unsigned, or local build, and SIP state.
- Full adapter/cable chain, host controller, bus/external power, and other bus devices.
- Reproduction steps, expected/observed result, approximate time, and last working
  build for a regression. Describe power cycling, reconnecting, and restart conditions.

For audio, distinguish discovery, Core Audio publication, stream start, **physical
playback**, and **capture of a real signal**. Report rates, channel/port mapping,
clock source, application, duration, and what was not tested. Telemetry saying
“streaming” can coexist with silence. For DV, scanners, or disks, name the application
and operation actually completed; a device appearing is not a successful capture/scan.

## Attach evidence from that run

| Situation | Useful evidence |
| --- | --- |
| Any connected-device problem | Complete startup/reproduction **System Logs**, meaningful **1394 Diagnostics** |
| DICE/TCAT audio | **DICE Report**, clock/rate/geometry and routing snapshots when available |
| AV/C audio or control | **AV/C Report** JSON dump or text export, relevant command exchanges |
| Crash or kernel panic | Driver `.ips` or panic report, startup/reproduction logs and exact triggering action |
| Extension will not load | `systemextensionsctl list`, system/crash logs, exact installation error |
| Silence or wrong channels | Known physical signal/connection, recording or measurements, tested ports and app permissions |
| Success | Tested functions/configurations, build, relevant logs/reports or other supporting evidence |

See [[Logging]] for export and fallback collection instructions. Attach original files
as-is; do not reconstruct their contents in prose. Label files from different builds
and trials. Avoid blank 1394 reports saying “driver not loaded”; they do not reveal
device state. If a report or log cannot be collected, explain why and submit the
available evidence. Missing diagnostics should not prevent an initial report.

Descriptions and screenshots help interpret evidence, but descriptions alone usually
cannot explain initialization, timing, routing, or lifetime failures. For example,
a physical meter stopping is a useful symptom; startup logs and crash stacks reveal
where to investigate. Check that an update really loaded the new driver before retesting.

## Verify the running extension

```bash
systemextensionsctl list
```

The current identifier is `net.asfw.driver`; check version/build and
`[activated enabled]`. Compare it with the app version and build recorded in startup
logs. Activation is not proof of successful attachment. If an old instance is still
terminating, reboot and check again. Signed hosted builds do not require SIP disabled.
See [[Installing]] and [[Troubleshooting]].

## What especially helps now

Check [[Device Compatibility|Device-Compatibility]] for enabled but unverified models,
reported failures, and missing coverage. Multi-stream devices, hardware revisions,
MOTU/Mackie/RME models, rate changes, and reconnect/recovery results are particularly
useful. Keep the test focused on one device/configuration before adding more variables.

Discuss substantial code changes before implementing them; read
[CONTRIBUTING.md](https://github.com/mrmidi/ASFireWire/blob/main/CONTRIBUTING.md).
