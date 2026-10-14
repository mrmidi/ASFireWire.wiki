# Troubleshooting

Community-maintained — please add symptoms and workarounds you find.

For hosted-release installation, use [the website guide](https://www.asfw.net/install/)
and [[Installing]]. Local and older unsigned packages have a separate signing path. This page collects *symptoms*, not install steps.

---

## Install and loading

**`Missing entitlement com.apple.developer.system-extension.install`**
The release was not signed with entitlements embedded. This is a packaging bug in the
build — [open an issue](https://github.com/mrmidi/ASFireWire/issues). Do **not** work
around it with boot-args.

**The extension never appears in `systemextensionsctl list`**
For the hosted signed build, SIP can remain enabled. Check the installation approval,
correct bundle identifier and startup/crash logs. Local ad-hoc builds have different
requirements; see [[Building and Signing|Building-and-Signing]] rather than applying
the old SIP-disabled recipe to signed releases.

**macOS refuses to open the app**
Record the exact error and check crash/system logs. Signed/notarized status is not proof
that provisioning and entitlements are valid; a past packaging failure was corrected in
[#181](https://github.com/mrmidi/ASFireWire/issues/181). Redownload the corrected build
when directed. Do not bypass a hosted signing failure with boot arguments or generic
quarantine-removal commands.

**Installed, but nothing happens when I plug in an interface**
Confirm the host adapter enumerates at all — a Thunderbolt-to-FireWire adapter that macOS
does not see is a hardware/cabling issue before it is a driver issue.

**Using a PCIe FireWire card, and the driver is completely silent**
Check the matching rules for your exact build. Current `main` matches Agere vendor
controllers of the FireWire OHCI class for the main service, while the SCSI HBA still
matches only FW643. Other vendors do not match automatically. Matching permits testing;
it does not verify a chipset. See
[[Adding a PCIe FireWire Card|Adding-a-PCIe-FireWire-Card]].

**The app updated, but behavior and driver logs are unchanged**
Compare the loaded driver build in `systemextensionsctl list` and startup logs with the
app. An old terminating instance may require a reboot; see the actual upgrade evidence
in [#192](https://github.com/mrmidi/ASFireWire/issues/192).

**The device appears or telemetry moves, but audio is silent**
Separate playback and capture tests with a known physical signal. Record clock/rate,
ports, routing state where available, application permissions, and reconnect/power-cycle
conditions. Preserve logs from startup through reproduction. Known device-specific
results and regressions are in [[Device Compatibility|Device-Compatibility]].

**Services remain registered after a crash**
Check `/Library/Logs/DiagnosticReports/net.asfw.driver-*.ips` and startup evidence.
An I/O Registry entry does not prove a healthy driver instance. Collect logs first and
restart the incomplete/crashed instance before attributing symptoms to audio routing.

---

## Errors reported by the app during install

The app verifies against the I/O Registry after macOS reports success, so it can tell you
that an install *didn't really work* rather than silently appearing to succeed. These are
the messages it can show.

**"Cannot replace ASFW build N with build N: the replacement is not newer."**
This message appears only when **Require a newer build** is enabled in **Overview →
Driver Management**. With the guard off (the default), the app does not reject the
replacement based on its version. macOS may still decide that an identical bundle is
not a replacement, but the app will no longer block the request itself.

If you enable the guard and build locally, `./build.sh --no-bump` deliberately keeps the
build number unchanged. Build without `--no-bump` to increment it, or turn the guard off
for local development. If a downloaded release is rejected with the guard enabled,
please [open an issue](https://github.com/mrmidi/ASFireWire/issues) with both build
numbers.

**"ASFW was enabled, but ASFWDriver did not attach to the FireWire PCI controller."**
The extension loaded, but never bound to a controller. Usually the adapter is absent or
asleep — reconnect it and retry. For a PCIe FireWire card, first inspect matching for that chipset; see
[[Adding a PCIe FireWire card|Adding-a-PCIe-FireWire-Card]].

**"ASFW has an orphaned DriverKit server with no attached services."**
A previous driver process is still registered but owns nothing — usually a teardown that
did not complete. Quit ASFW and reboot before installing the newer build.

**"ASFW deactivation completed, but the driver or DriverKit server did not terminate."**
macOS accepted the uninstall but something is still resident. Reboot before reinstalling,
and confirm with `systemextensionsctl list` that no ASFW entry remains.

**"A driver activation/deactivation request is already in progress."**
Two install operations overlapped. Wait for the first to finish; the system-extension
request is asynchronous and can take a few seconds while awaiting approval.

---

## Boot problems

If the Mac does not boot normally after a change, enter Recovery using the procedure
for your Mac (Apple silicon: hold the power button → **Options**; Intel uses a different
startup procedure). Use recovery guidance for the current macOS installation. Do not delete files from `/Library/SystemExtensions`
manually.

---

## Adding to this page

Include the release tag, the hardware, and the exact symptom. If you found a workaround,
say whether it fixes the problem or only hides it.
