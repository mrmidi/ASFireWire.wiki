# Device compatibility

This is the detailed public compatibility reference. **Implementation** means the
published repository `main` source; **verification** means the reported function actually
worked on a particular device/configuration/build. They are different facts.

Updated 20 October 2026. The tested-device lists below record working reports and their sources.

## Reading the evidence

The working lists record devices reported working, with a source where available. If a model is not listed, there is no public report here yet; that does not mean it will not work. Try it and share what happens using [[Reporting Issues|Reporting-Issues]] and [[Logging]].

## Vendor FireWire control software

Vendor utilities such as TotalMix, DigiCheck, MixControl, and similar FireWire control apps were built for Apple’s `IOFireWireFamily`, which is no longer part of macOS. They cannot communicate with devices through ASFireWire. Please do not test or report those apps as ASFW failures.

This does not apply to Storage/SBP-2 devices. Apps that communicate with a device using SCSI use macOS’s SCSI path, which ASFireWire supports; examples include Hasselblad Phocus and VueScan.

DICE devices should retain their reported manufacturer/model names in the app,
Core Audio, and hardware reports. “Shared DICE” below describes protocol handling,
not a replacement device name. Older “Generic DICE” display-name observations are
build-specific history; naming fixes and audio results are recorded separately.

## Hosts and controllers

| Host or controller | Implementation / evidence | Limits |
| --- | --- | --- |
| Apple Thunderbolt 3 → TB2 → FireWire 800 | Maintainer-tested reference chain, including M1 MacBook Air; other host results are configuration-specific | Requires actual Thunderbolt, not merely a USB-C connector |
| Intel Macs | Contributor reported playback and analog input with Saffire Pro 40 on an iMac 13,1, OCLP setup, local/ad-hoc 0.5.0 build 14: [#193](https://github.com/mrmidi/ASFireWire/issues/193) | Does not validate every Intel Mac, patched OS, or the hosted Apple-silicon install guide |
| Agere/Lucent OHCI PCIe controllers | Current main-service personality matches vendor `0x11c1` with FireWire OHCI class `0x0c0010` | Matching is not a hardware test; SCSI HBA still matches FW643 `0x590111c1` only |
| Other PCIe OHCI vendors | Not automatically matched by those main-service rules | Include controller vendor/device IDs and the connection setup in [Reporting Issues](https://github.com/mrmidi/ASFireWire/wiki/Reporting-Issues) |

## Audio interfaces: reported working

Devices are grouped by vendor. The chipset/family column is included where the current
compatibility notes identify it; “Not recorded” means that detail has not been established
here. Each entry below has a reported hardware result; links point to the available evidence.

| Vendor | Device | Chipset / family | Evidence |
| --- | --- | --- | --- |
| Alesis | iO\|26 | DICE / TCAT | [Issue #211](https://github.com/mrmidi/ASFireWire/issues/211) |
| Apogee | Duet FireWire | Oxford AV/C | [Changelog](https://github.com/mrmidi/ASFireWire/blob/main/CHANGELOG.md) |
| Avid | Mbox Pro, 3rd generation | DICE / TCAT | [PR #162](https://github.com/mrmidi/ASFireWire/pull/162) |
| Focusrite | Saffire Pro 24 DSP | DICE / TCAT | Maintainer testing |
| Focusrite | Saffire Pro 24 | DICE / TCAT | [Issue #159](https://github.com/mrmidi/ASFireWire/issues/159) |
| Focusrite | Saffire Pro 40, TCD2220 | DICE / TCAT | [Issue #193](https://github.com/mrmidi/ASFireWire/issues/193); contributor reports |
| Mackie | Onyx 1640i, serial 204 | Not recorded | [Gearspace hardware-testing thread](https://gearspace.com/threads/firewire-audio-on-macos-tahoe-looking-for-hardware-testers.1469535/) |
| M-Audio | FireWire 1814 | BeBoB | [PR #143](https://github.com/mrmidi/ASFireWire/pull/143) |
| M-Audio | ProjectMix I/O | BeBoB | Contributor history in [issue #99](https://github.com/mrmidi/ASFireWire/issues/99) |
| Midas | Venice F24 | Not recorded | Community-reported working; source not linked |
| Midas | Venice F32 | DICE / TCAT | Contributor report by [@alicankaralar](https://github.com/alicankaralar) |
| MOTU | UltraLite-mk3 FireWire | MOTU V3 | [Issue #192](https://github.com/mrmidi/ASFireWire/issues/192) |
| PreSonus | StudioLive 16.0.2 | DICE / TCAT | Contributor report by [@klochowicz](https://github.com/klochowicz) |
| PreSonus | StudioLive 32.4.2 AI | DICE / TCAT | [Issue #190](https://github.com/mrmidi/ASFireWire/issues/190) |
| PreSonus | FireStudio 2626 | DICE / TCAT | [Issue #189](https://github.com/mrmidi/ASFireWire/issues/189) |
| Prism Sound | Orpheus | Not recorded | [Gearspace hardware-testing thread](https://gearspace.com/threads/firewire-audio-on-macos-tahoe-looking-for-hardware-testers.1469535/) |
| Prism Sound | ADA-8XR | Not recorded | [PR #210](https://github.com/mrmidi/ASFireWire/pull/210) |
| RME | Fireface 400 | Not recorded | [Issue #211](https://github.com/mrmidi/ASFireWire/issues/211) |
| RME | Fireface 800 | Not recorded | Community report on Discord; [PR #196](https://github.com/mrmidi/ASFireWire/pull/196) |
| TerraTec | PHASE 88 Rack | BeBoB | [Changelog](https://github.com/mrmidi/ASFireWire/blob/main/CHANGELOG.md) |

## DV camcorders (IEC 61883-2)

Historical Panasonic result retained from this wiki; the tested ASFW build was not
recorded.

ASFireWire can capture DV from MiniDV camcorders to raw `.dv` files, and drive the tape
transport (play / stop / rewind) over AV/C from the app's **DV Capture** view.

> [!NOTE]
> **DV capture and audio receive are mutually exclusive** — both use isochronous receive
> context 0, and starting one while the other runs returns "busy". This is expected
> behaviour, not a bug.

| Device | Evidence |
|---|---|
| Panasonic MiniDV camcorder | Contributor report by [@hoffmabc](https://github.com/hoffmabc); handling hardening by [@gdemontalivet](https://github.com/gdemontalivet). DV capture over FireWire 400 on macOS 26 and tape transport control were reported. |

Both SPH=0 streams (consumer camcorders, timestamp in CIP.SYT) and SPH=1 (per-block
source packet header) are handled. Reports from other camcorders — especially NTSC
models and anything that isn't Panasonic — are wanted.

## SBP-2 / SCSI devices

These applications communicate with the device using SCSI through macOS. This is separate from FireWire vendor control software described above.

| Device | Evidence |
|---|---|
| Nikon Coolscan 9000 (LS-9000) | VueScan · [@mhellevang](https://github.com/mhellevang) |
| Nikon Coolscan 4000 (LS-4000) | VueScan · [@mhellevang](https://github.com/mhellevang); Negpy (nkscan) · COXOS |
| Hasselblad H4D-50MS | Phocus · [PR #207 test report](https://github.com/mrmidi/ASFireWire/pull/207#issuecomment-6241603703). Phocus captured and transferred the original 1:1 image over ASFW’s SBP-2/SCSI path. One capture using the physical shutter hung and required disconnecting power from the camera and FireWire chain. |

---

## Requested / not supported

| Device / family | Discussion |
| --- | --- |
| RATOC FR1SX FireWire-to-SCSI converter | [#44](https://github.com/mrmidi/ASFireWire/issues/44) |
| FireWire iPod | [#34](https://github.com/mrmidi/ASFireWire/issues/34) |
| Tascam family | [#81](https://github.com/mrmidi/ASFireWire/issues/81); MOTU implementation does not establish Tascam support |

## Adding your result

Use [[Reporting Issues|Reporting-Issues]] and attach the relevant exports from [[Logging]].
Credit the tester, link the evidence, identify build/revision/configuration, and state
which functions were verified. Preserve negative results and earlier successes rather
than replacing them with a single “works” label. Unknown builds stay explicitly unknown.
