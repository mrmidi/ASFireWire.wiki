# Device compatibility

This is the detailed public compatibility reference. **Implementation** means the
current local `main` source; **verification** means the reported function actually
worked on a particular device/configuration/build. They are different facts.

Updated 14 October 2026 against local `main` (`99a1fbc0`) and the reports linked below.
Some integrated source changes are not yet pushed; hosted-build results are labeled
separately. Unknown build/revision information is stated rather than inferred.

## Reading the evidence

- **Maintainer verified**: directly tested by the maintainer, with the listed coverage.
- **Contributor verified**: a contributor's result, credited and bounded by its build/configuration.
- **Enabled, unverified**: an implementation will attempt operation, without a recorded functional result.
- **Recognized only**: identity exists but an operational path is intentionally disabled.
- **Reported failure/partial result**: preserves a tested limitation alongside earlier successes.

Discovery, Core Audio publication, and advancing packet counters do not prove sound.
A past test does not prove all channels, rates, firmware revisions, or recovery modes.
Submit results using [[Reporting Issues|Reporting-Issues]] and [[Logging]].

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
| Other PCIe OHCI vendors | Not automatically matched by those main-service rules | Include controller vendor/device IDs and the connection setup in [[Reporting Issues|Reporting-Issues]] |

## Audio interfaces: functional reports

| Device | Family | Verified behavior and source | Build / limits |
| --- | --- | --- | --- |
| Apogee Duet FireWire | Oxford / AV/C | Maintainer: playback/capture; current lifecycle hardware test recorded in [changelog](https://github.com/mrmidi/ASFireWire/blob/main/CHANGELOG.md) | Hardware-tested during 0.5.0 work; not every control/rate combination verified |
| TerraTec PHASE 88 Rack | BeBoB / AV/C | Maintainer: streaming, including post-beta.4 startup fixes and 0.5.0 lifecycle work | See changelog; distinguish startup/capture from device-control completeness |
| Focusrite Saffire Pro 24 DSP | DICE / TCAT | Maintainer: duplex streaming and current lifecycle work | Maintainer reference device; not evidence for the plain Pro 24 or all DICE models |
| Focusrite Saffire Pro 24 | DICE / TCAT | Contributor [@edudnyk](https://github.com/edudnyk): playback, reports attached in [#159](https://github.com/mrmidi/ASFireWire/issues/159) | 0.3.1, Mac Studio M4 Max, reported macOS 27.0; capture was not independently established by that report |
| Focusrite Saffire Pro 40, original TCD2220 | DICE / TCAT | **Full-duplex working**: 20×20 at 48 kHz by [@evan-luther](https://github.com/evan-luther); playback and analog-input success by [@saxfun](https://github.com/saxfun) in [#193](https://github.com/mrmidi/ASFireWire/issues/193). Maintainer reconfirmed full duplex, 14 October 2026 | #193: Intel/OCLP, 0.5.0 build 14. Build for the latest maintainer confirmation not specified |
| PreSonus StudioLive 16.0.2 | DICE / TCAT | Historical full duplex 16-in/16-out by [@klochowicz](https://github.com/klochowicz) | Build not recorded in the original wiki; current lifecycle retest needed |
| Midas Venice F32 | Multi-stream DICE | Historical 32×32 duplex, 44.1/48 kHz and host-driven rate switching by [@alicankaralar](https://github.com/alicankaralar) | Two 16-channel streams per direction; original build unspecified |
| Midas Venice F24 | Multi-stream DICE | **Working**, reconfirmed by the maintainer, 14 October 2026; contributor playback report at S200, 30 September 2026 | Earlier diagnostic v0.3.1 report used S200. Build and additional test coverage for the latest confirmation not specified |
| Avid Mbox Pro, 3rd generation | DICE / TCAT | [@KinoLab07](https://github.com/KinoLab07): physical outputs/headphones/XLR inputs at 48 kHz in [#162](https://github.com/mrmidi/ASFireWire/pull/162) | Contributor development implementation, shipped in beta.1; Apple silicon, reported macOS 26.7. Not a blanket validation of other Avid devices |
| M-Audio FireWire 1814 | BeBoB special firmware | Maintainer: playback/capture and cold bootloader-to-operational start, [#143](https://github.com/mrmidi/ASFireWire/pull/143) | Validated/start-pinned **48 kHz** path; higher rates/optical modes not covered by that result |
| M-Audio ProjectMix I/O | BeBoB special firmware | **Working**, confirmed by the maintainer, 14 October 2026; contributor history in [#99](https://github.com/mrmidi/ASFireWire/issues/99) | Latest confirmed build/rate/channel coverage not specified; earlier silence/capture-alignment investigation is retained in the [changelog](https://github.com/mrmidi/ASFireWire/blob/main/CHANGELOG.md) |
| MOTU UltraLite-mk3, FireWire | MOTU V3 | [@cpoohee](https://github.com/cpoohee): streams at 44.1/48 kHz on build 20, still streaming on build 22, [#192](https://github.com/mrmidi/ASFireWire/issues/192) | Some physical channel mappings tested; not all connectors tested. Naming/mapping limitations reported. Hybrid is a separate unsupported identity |
| RME Fireface 800 | RME vendor protocol | [@Claudius762](https://github.com/Claudius762): 33 successful start/stop cycles and audible playback in [#196](https://github.com/mrmidi/ASFireWire/pull/196) | 0.5.0 build 19; 48 kHz, firmware 0x024d. Playback/start evidence does not establish all outputs or capture |
| Prism Sound Orpheus | FireWire audio | **Working**, reported in the [Gearspace hardware-testing thread](https://gearspace.com/threads/firewire-audio-on-macos-tahoe-looking-for-hardware-testers.1469535/#post-17924780) and confirmed by the maintainer, 14 October 2026 | Build, rates, channel coverage, and reporter attribution not available in this update |

### Reported limitations and test history

| Device / configuration | Latest linked observation | Consequence |
| --- | --- | --- |
| Saffire Pro 40 TCD2220, unit in [#188](https://github.com/mrmidi/ASFireWire/issues/188) | Earlier build-specific investigation by [@unthingable](https://github.com/unthingable): zero capture on build 17, meter suppression and topology-request crashes on build 21 | Full-duplex operation is confirmed for the model above; this separate unit’s build-17/21 reports remain in the issue history |
| Saffire Pro 40 TCD3070 | [@audioplatinum](https://github.com/audioplatinum), [#185](https://github.com/mrmidi/ASFireWire/issues/185): recognized, no sound/stream start | Shared DICE handling is enabled in source, not recognized-only; different silicon and discovery constraints need hardware-specific investigation |
| PreSonus StudioLive 32.4.2 AI | [@cpoohee](https://github.com/cpoohee), [latest build-22 report in #190](https://github.com/mrmidi/ASFireWire/issues/190#issuecomment-6159441403): correctly named “PreSonus StudioLive 32.4.2 - ASFW”; playback/capture still silent at 44.1/48 kHz | Audio MIDI Setup rate changes revert; streaming does not resume reliably after hardware rate changes. Logs attached, 14 October 2026 |
| PreSonus FireStudio 2626 | Hardware capture/failure investigation in [#189](https://github.com/mrmidi/ASFireWire/issues/189) | A report is not proof of an enabled, functioning model-specific path |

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
| Alesis iO14 / iO26 | Shared DICE enabled | Functional evidence needed |
| MOTU 828mkII, UltraLite, 896HD, Traveler, 8pre | V2; original contributions by [@deweydb](https://github.com/deweydb) and [@Dreambrother7](https://github.com/Dreambrother7), [#114](https://github.com/mrmidi/ASFireWire/pull/114), later shared stack | All these FireWire identities are now enabled; they are not recognized-only. Individual model/rate tests needed |
| MOTU 828mk3, 896mk3, Traveler-mk3 | V3 FireWire; shared stack. 828mk3 captures/contribution by [@cube666999](https://github.com/cube666999) in [#191](https://github.com/mrmidi/ASFireWire/pull/191) | Timing captures and superseded development work do not independently validate restored current-main behavior |
| Original MOTU 828 / 896 | V1 enabled in current local source | Check exact installed build; older releases gated V1 validation. Hardware evidence needed |
| Mackie Onyx 400F | Echo Fireworks, contribution by [@ottendorfcipher](https://github.com/ottendorfcipher), [#107](https://github.com/mrmidi/ASFireWire/pull/107) | EFC/HWINFO-gated 10×10 implementation; no audio result recorded |
| Mackie Onyx-i Oxford run | AV/C, live 820i identity/format capture by [@ottendorfcipher](https://github.com/ottendorfcipher), [#100](https://github.com/mrmidi/ASFireWire/issues/100) | Captured identity/format is not a physical playback/capture test |
| Mackie Onyx 1640i DICE run, Blackbird | Shared DICE enabled | Oxford 1640i is a different recognized-only entry; revision matters |
| Weiss INT202 / INT203 | DICE, output-only HAL policy while wire transport remains duplex | No hardware validation; do not infer a working capture device from duplex packets |
| Weiss Vesta, DAC2/Minerva, DAC202, Maya, MAN301 | Weiss DAC policy, output-only HAL exposure | Source enablement without device tests |
| Weiss ADC2 / AFI1 | Shared DICE duplex | No hardware validation |
| RME Fireface 400 | Vendor protocol, 48 kHz path | No recorded hardware run; FF800 playback does not validate FF400 |

Generic AV/C best-effort publication derives capabilities from device discovery for
uncatalogued BeBoB/Oxford units. Shared DICE handling also supports appropriately recognized
Config ROM units. Neither path overrides firmware safety gates or guarantees sound.
M-Audio special firmware deliberately bypasses generic AV/C probing; bootloader
identities are not audio endpoints. FW410, Audiophile, Solo, Ozonic and NRV10 need
firmware handling not supplied by the current supported special-firmware path.

## Recognized but not operationally enabled

| Device | Reason / distinction |
| --- | --- |
| Mackie Onyx 1640i **Oxford** entry | No operational profile/protocol selected for that identity; DICE run is enabled separately |
| Mackie Onyx 1200F | Recognized Echo Fireworks identity, no enabled operational profile |
| MOTU UltraLite-mk3 Hybrid, 828mk3 Hybrid, 896mk3 Hybrid | Hybrid identities recognized but disabled; FireWire-only mk3 results do not apply |
| MOTU Audio Express, Track16, 4pre | Recognized without operational audio selection |
| MOTU V4HD subdevices | Recognized identities without an audio model |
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

## SBP-2 / SCSI devices (scanners, disks)

Historical results retained from this wiki; the tested ASFW build was not recorded.
They do not independently validate every later release or other scanner/disk models.

| Device | Status | Verified by | Notes |
|---|---|---|---|
| Nikon Coolscan 9000 (LS-9000) | Works | Contributor ([@mhellevang](https://github.com/mhellevang)) | Film scanner; the device the HBA was developed against. Scanning verified in VueScan, including sleep/wake and unplug/re-plug |
| Nikon Coolscan 4000 (LS-4000) | Works | Contributor ([@mhellevang](https://github.com/mhellevang)) | Plug and play — no modifications needed. Scanned at 2000 dpi in VueScan |
| Nikon Coolscan 8000 | Unverified expectation | [@mhellevang](https://github.com/mhellevang) | Historical expectation, not a recorded successful scan. |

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
