# Device compatibility

This is the detailed public compatibility reference. **Implementation** means the
published repository `main` source; **verification** means the reported function actually
worked on a particular device/configuration/build. They are different facts.

Updated 20 October 2026. The tested-device lists below record working reports and their sources.

## Reading the evidence

The working lists record a device reported working, with a source where available. Models without a result here are unclassified. Submit new results using [[Reporting Issues|Reporting-Issues]] and [[Logging]].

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

### Oxford / AV/C

| Device | Result | Source |
| --- | --- | --- |
| Apogee Duet FireWire | Works | Maintainer report; [changelog](https://github.com/mrmidi/ASFireWire/blob/main/CHANGELOG.md) |

### BeBoB

| Device | Result | Source |
| --- | --- | --- |
| TerraTec PHASE 88 Rack | Works | Maintainer report; [changelog](https://github.com/mrmidi/ASFireWire/blob/main/CHANGELOG.md) |
| M-Audio FireWire 1814 | Works | Maintainer report; [PR #143](https://github.com/mrmidi/ASFireWire/pull/143) |
| M-Audio ProjectMix I/O | Works | Maintainer report; contributor history in [issue #99](https://github.com/mrmidi/ASFireWire/issues/99) |

### DICE / TCAT

| Device | Result | Source |
| --- | --- | --- |
| Focusrite Saffire Pro 24 DSP | Works | Maintainer report |
| Focusrite Saffire Pro 24 | Works | [Issue #159](https://github.com/mrmidi/ASFireWire/issues/159) |
| Focusrite Saffire Pro 40, TCD2220 | Works | [Issue #193](https://github.com/mrmidi/ASFireWire/issues/193); contributor reports |
| Alesis iO\|26 | Works | [Issue #211](https://github.com/mrmidi/ASFireWire/issues/211) |
| PreSonus StudioLive 16.0.2 | Works | Contributor report by [@klochowicz](https://github.com/klochowicz) |
| PreSonus StudioLive 32.4.2 AI | Works | [Issue #190](https://github.com/mrmidi/ASFireWire/issues/190) |
| PreSonus FireStudio 2626 | Works | [Issue #189](https://github.com/mrmidi/ASFireWire/issues/189) |
| Midas Venice F32 | Works | Contributor report by [@alicankaralar](https://github.com/alicankaralar) |
| Midas Venice F24 | Works | Maintainer report |
| Avid Mbox Pro, 3rd generation | Works | [PR #162](https://github.com/mrmidi/ASFireWire/pull/162) |
| Mackie Onyx 1640i, serial 204 | Works | [Gearspace hardware-testing thread](https://gearspace.com/threads/firewire-audio-on-macos-tahoe-looking-for-hardware-testers.1469535/) |

### MOTU V3

| Device | Result | Source |
| --- | --- | --- |
| UltraLite-mk3 FireWire | Works | [Issue #192](https://github.com/mrmidi/ASFireWire/issues/192) |

### RME

| Device | Result | Source |
| --- | --- | --- |
| Fireface 400 | Works | [Issue #211](https://github.com/mrmidi/ASFireWire/issues/211) |
| Fireface 800 | Works | Community report on Discord; [PR #196](https://github.com/mrmidi/ASFireWire/pull/196) |

### Prism Sound

| Device | Result | Source |
| --- | --- | --- |
| Orpheus | Works | [Gearspace hardware-testing thread](https://gearspace.com/threads/firewire-audio-on-macos-tahoe-looking-for-hardware-testers.1469535/) |
| ADA-8XR | Works | [PR #210](https://github.com/mrmidi/ASFireWire/pull/210) |

## Enabled in source without current functional verification

The [device definitions](https://github.com/mrmidi/ASFireWire/tree/main/ASFWDriver/DeviceProfiles/Audio/Definitions)
and runtime probing determine attempted support. “Supported” in the catalog is an
implementation disposition, not a certification. Rates advertised by hardware can
still be limited by the build's validation policy or device-specific startup rules.

| Devices | Implementation / provenance | Missing evidence or restriction |
| --- | --- | --- |
| Saffire Pro 14 | Dedicated DICE definition | Functional report on current code |
| Liquid Saffire 56, Saffire Pro 26 | Shared DICE | Device-resolved geometry/rates; hardware validation needed |
| StudioLive 16.4.2 | Shared DICE | Functional report; do not borrow the 16.0.2 result |
| StudioLive 24.4.2 | Multi-stream DICE; contributed capture, [#122](https://github.com/mrmidi/ASFireWire/pull/122), [#124](https://github.com/mrmidi/ASFireWire/pull/124), [#115](https://github.com/mrmidi/ASFireWire/issues/115) | Captured geometry (16+10 playback / 16+16 capture) is not a streaming test |
| FireStudio Project | DICE; register capture and earlier branch result in [#105](https://github.com/mrmidi/ASFireWire/pull/105) | Earlier 44.1/48 kHz playback evidence does not retest the current lifecycle |
| Midas Venice F16 | Shared Venice definition, resolved reported geometry | No functional result recorded |
| Alesis MultiMix 8/12/16 | Shared DICE identity; 12-input-unit capture | Range names are geometry-derived; no functional test recorded. MultiMix 16 multi-stream behavior needs its own test |
| Alesis iO14 | Shared DICE enabled | Functional evidence needed |
| MOTU 828mkII, UltraLite, 896HD, Traveler, 8pre | V2; original contributions by [@deweydb](https://github.com/deweydb) and [@Dreambrother7](https://github.com/Dreambrother7), [#114](https://github.com/mrmidi/ASFireWire/pull/114), later shared stack | V2 identities are enabled in published source; individual model/rate tests needed |
| MOTU 828mk3, 896mk3, Traveler-mk3 | V3 FireWire; shared stack. 828mk3 captures/contribution by [@cube666999](https://github.com/cube666999) in [#191](https://github.com/mrmidi/ASFireWire/pull/191) | Contribution/capture history is not a functional test of every model or rate |
| Mackie Onyx 400F | Echo Fireworks, contribution by [@ottendorfcipher](https://github.com/ottendorfcipher), [#107](https://github.com/mrmidi/ASFireWire/pull/107) | EFC/HWINFO-gated 10×10 implementation; no audio result recorded |
| Mackie Onyx-i Oxford run | AV/C, live 820i identity/format capture by [@ottendorfcipher](https://github.com/ottendorfcipher), [#100](https://github.com/mrmidi/ASFireWire/issues/100) | Captured identity/format is not a physical playback/capture test |
| Weiss INT202 / INT203 | DICE, output-only HAL policy while wire transport remains duplex | No hardware validation; do not infer a working capture device from duplex packets |
| Weiss Vesta, DAC2/Minerva, DAC202, Maya, MAN301 | Weiss DAC policy, output-only HAL exposure | Source enablement without device tests |
| Weiss ADC2 / AFI1 | Shared DICE duplex | No hardware validation |

Generic AV/C best-effort publication derives capabilities from device discovery for
uncatalogued BeBoB/Oxford units. Shared DICE handling also supports appropriately recognized
Config ROM units. Neither path overrides firmware safety gates or guarantees sound.
M-Audio special firmware deliberately bypasses generic AV/C probing; bootloader
identities are not audio endpoints. FW410, Audiophile, Solo, Ozonic and NRV10 need
firmware handling not supplied by the current supported special-firmware path.

## Recognized but not operationally enabled

| Device | Reason / distinction |
| --- | --- |
| Mackie Onyx 1200F | Recognized Echo Fireworks identity, no enabled operational profile |
| MOTU UltraLite-mk3 Hybrid, 828mk3 Hybrid, 896mk3 Hybrid | Hybrid identities recognized but disabled; FireWire-only mk3 results do not apply |
| MOTU Audio Express, Track16, 4pre | Recognized without operational audio selection |
| Original MOTU 828 / 896 | V1 audio is disabled by default in published source; a separate validation build flag exists |
| M-Audio 1814 bootloader persona | Bootloader preparation only; operational firmware must appear before audio |

## DV camcorders (IEC 61883-2)

Historical Panasonic result retained from this wiki; the tested ASFW build was not
recorded.

ASFireWire can capture DV from MiniDV camcorders to raw `.dv` files, and drive the tape
transport (play / stop / rewind) over AV/C from the app's **DV Capture** view.

> [!NOTE]
> **DV capture and audio receive are mutually exclusive** — both use isochronous receive
> context 0, and starting one while the other runs returns "busy". This is expected
> behaviour, not a bug.

| Device | Status | Verified by | Notes |
|---|---|---|---|
| Panasonic MiniDV camcorder | Capture works | Contributor ([@hoffmabc](https://github.com/hoffmabc))<br>Hardening ([@gdemontalivet](https://github.com/gdemontalivet)) | Over FireWire 400 on macOS 26; tape transport control confirmed |

Both SPH=0 streams (consumer camcorders, timestamp in CIP.SYT) and SPH=1 (per-block
source packet header) are handled. Reports from other camcorders — especially NTSC
models and anything that isn't Panasonic — are wanted.

## SBP-2 / SCSI devices

These applications communicate with the device using SCSI through macOS. This is separate from FireWire vendor control software described above.

| Device | Result | Application / source | Note |
|---|---|---|---|
| Nikon Coolscan 9000 (LS-9000) | Works | VueScan · [@mhellevang](https://github.com/mhellevang) | |
| Nikon Coolscan 4000 (LS-4000) | Works | VueScan · [@mhellevang](https://github.com/mhellevang); Negpy (nkscan) · COXOS | |
| Hasselblad H4D-50MS | Works | Phocus · [PR #207 test report](https://github.com/mrmidi/ASFireWire/pull/207#issuecomment-6241603703) | Phocus captured and transferred the original 1:1 image over ASFW’s SBP-2/SCSI path. One capture using the physical shutter hung and required disconnecting power from the camera and FireWire chain. |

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
