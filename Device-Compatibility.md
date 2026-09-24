# Device compatibility

What is known to work, and who verified it. **In tree** below means current `main`;
hardware results are labeled with their tested build when that matters. Check the
release tag you installed: `v0.3.0` predates the M-Audio support and later bus fixes.
The page combines the
[README](https://github.com/mrmidi/ASFireWire/blob/main/README.md),
contributor reports, and maintainer hardware results. An enabled profile is not, by
itself, a verified audio result.

**Please add a row if you test something.** A report of hardware *not* working is as
useful as one that does — see [[Reporting Issues|Reporting-Issues]].

Provenance labels used below:

- **Maintainer** — hardware the maintainer owns and tests against directly
- **Contributor** — verified by someone else on their own hardware
- **In tree, unverified** — code support exists, but nobody has confirmed it on real hardware
- **Recognized only** — the device is identified, but audio is deliberately not enabled yet

---

## Host controllers

| Adapter | Status | Verified by | Notes |
|---|---|---|---|
| Apple Thunderbolt 3 → TB2 → FireWire 800 adapter chain | **Works** | Maintainer | The maintainer's reference configuration; contributor reports may use other chains |
| PCIe FireWire / OHCI cards | **Not supported yet** | — | The driver matches exactly one PCI ID (`0x590111c1`, the Agere FW643 in the Apple adapter). Other cards are never matched by IOKit, so the driver does not start for them at all. Adding your card's ID is a small change — see **[[Adding a PCIe FireWire card\|Adding-a-PCIe-FireWire-Card]]** |

---

## Audio interfaces

### Verified working

| Device | Family | Status | Verified by | Notes |
|---|---|---|---|---|
| Apogee Duet FireWire | OXFW | Works | Maintainer | |
| Terratec PHASE 88 Rack | BeBoB | Works | Maintainer | |
| Focusrite Saffire Pro 24 DSP | DICE / TCAT | Works | Maintainer | |
| M-Audio FireWire 1814 | BeBoB / special firmware | Works at 48 kHz — **on `main` via [#143](https://github.com/mrmidi/ASFireWire/pull/143)** | Maintainer | Playback and capture verified on real hardware, including a cold start through the bootloader cue and re-enumeration. The current path is fixed at 48 kHz; higher rates and optical modes are outside this result. This support is absent from `v0.3.0`. |
| M-Audio ProjectMix I/O | BeBoB / special firmware | Maintainer-reported working — **earlier development build** | Maintainer | Tested on hardware before the final #143 revision. It shares much of the 1814 path, but that result does not independently validate the merged revision or every mode. The audio path is now on `main`; it is absent from `v0.3.0`. |
| PreSonus StudioLive 16.0.2 | DICE / TCAT | Works | Contributor ([@klochowicz](https://github.com/klochowicz)) | Full duplex 16-in / 16-out |
| Midas Venice F32 | DICE / TCAT | Works | Contributor ([@alicankaralar](https://github.com/alicankaralar)) | Multi-stream DICE — two isoch streams per direction, 32×32 full duplex, 44.1 and 48 kHz, live host-driven rate switching |
| Focusrite Saffire Pro 40 (original, TCD2220) | DICE / TCAT | Works | Contributor ([@evan-luther](https://github.com/evan-luther)) | 20×20 full duplex at 48 kHz, on a MacBook Pro and an iMac. Multi-stream DICE — asymmetric 12+8 playback, 10+10 capture. **Original TCD2220 revision only** — see the note below on the TCD3070 |

> [!CAUTION]
> **MOTU and Mackie need re-validation after the current audio-engine work.**
> The payload-encoding and presentation-timing paths now sit behind new interfaces and
> MOTU has been migrated onto them — its wire framing, its per-block
> source-packet-header timing and its receive decode all moved. Mackie shares that same
> receive decode path, so it is exposed to the same changes even though nothing
> Mackie-specific was edited. None of it has run against either family's hardware.
>
> Neither family is maintainer-owned hardware, so a regression in either would not be
> caught locally. **If you own a MOTU or a Mackie interface, a test report against the
> next release is the most useful thing you can send.**

### Supported in tree, not yet confirmed on hardware

| Device | Family | Verified by | Notes |
|---|---|---|---|
| Focusrite Saffire Pro 14 | DICE / TCAT | — | Enabled in tree; testing wanted |
| Focusrite Saffire Pro 24 | DICE / TCAT | — | Enabled in tree; the **DSP** variant is maintainer-tested, the plain Pro 24 is not |
| MOTU 828mkII | MOTU protocol v2 | Contributors ([@deweydb](https://github.com/deweydb), [@Dreambrother7](https://github.com/Dreambrother7)) | Vendor register protocol, not AV/C or DICE — 3-byte PCM chunks behind a per-block source packet header, device DBS and SYT both unusable. Built on Jonathan Woodward's wire/codec layer, which [@deweydb](https://github.com/deweydb) derived his work from and forward-ported. Support landed in [#114](https://github.com/mrmidi/ASFireWire/pull/114); streaming additionally needed [#118](https://github.com/mrmidi/ASFireWire/pull/118), since a two-node bus with a non-contending peer has no IRM to allocate channels. The 828mkII's Config ROM was captured from a real unit, but **no audio-verified report is on record** |
| MOTU UltraLite | MOTU protocol v2 | Contributors ([@deweydb](https://github.com/deweydb), [@Dreambrother7](https://github.com/Dreambrother7)) | Same chunk layout as the 828mkII; differs only in a fetching-mode write. Enabled by inference from that shared layout, not from a capture of its own |
| Mackie Onyx 400F | Echo Fireworks | Contributor ([@ottendorfcipher](https://github.com/ottendorfcipher)) | EFC control plane on the AV/C+CMP base; static 10×10 geometry gated on the device's HWINFO. Added in [#107](https://github.com/mrmidi/ASFireWire/pull/107). **Never run against real hardware** |
| Mackie Onyx-i series (Oxford run) | OXFW / AV/C | Contributor ([@ottendorfcipher](https://github.com/ottendorfcipher)) | Identity and stream-format **captured** from a live **Onyx 820i** — that capture is what the profile is built on, but it is not an audio-verified result. The Onyx-i models share one identity (`0x081216`) and are told apart by reported geometry |
| Alesis MultiMix FireWire (8 / 12 / 16) | DICE / TCAT | — | All three publish the same vendor/model (`0x000595` / `0x000000`), so one row serves the range and the variant is told apart by reported geometry. A register dump from a **12-input unit** was contributed and is pinned as a test fixture; no streaming run yet. libffado clamps playback to one stream for the MultiMix **16** specifically — the contributed unit does not need that clamp, and the 16 is the untested case |
| PreSonus StudioLive 24.4.2 | DICE / TCAT | — | Enabled from a contributed register capture (asymmetric playback, 16 + 10). Profile landed in [#122](https://github.com/mrmidi/ASFireWire/pull/122), protocol wiring in [#124](https://github.com/mrmidi/ASFireWire/pull/124). Geometry is attested against the hardware it was dumped from; no streaming result recorded here yet |
| Midas Venice F16 | DICE / TCAT | — | Enabled through the shared Venice DICE profile; model name is derived from reported 16-channel geometry. No real-hardware validation yet. |
| Midas Venice F24 | DICE / TCAT | — | Enabled through the shared Venice DICE profile; model name is derived from reported 24-channel geometry. A tester reported that it did not publish to CoreAudio before the link-speed fix; hardware recheck after that fix is pending — see the note below. |
| Weiss INT202 | DICE / TCAT | — | Enabled in tree, **never run against real hardware**. Uses the DICE 2-channel stream layout. Its capture section stays operationally duplex but is deliberately hidden from CoreAudio by runtime policy, so it presents as playback-only |
| Weiss INT203 | DICE / TCAT | — | As INT202 — enabled, unverified |

> [!NOTE]
> The Weiss INT202/INT203 profiles are the highest-value untested devices in the tree.
> They are wired up and will attempt to stream, but nobody has ever connected one. If you
> own either, a single test report would be genuinely valuable — including a failure.

> [!IMPORTANT]
> **Saffire Pro 40 — the two revisions are not the same device.** The row above covers the
> **original** Pro 40 only. The later **TCD3070** revision carries a different chip and has
> no TCAT protocol extension, so the usual discovery path cannot read its stream format at
> all; it needs a supplied, rate-mode-keyed table instead (Linux does exactly this in
> `dice-focusrite.c`). It stays recognized-only until someone captures one. If you own a
> Pro 40, the revision matters — please say which in any report.

> [!WARNING]
> **Midas Venice F24 — latest hardware report failed; recheck needed.** The profile and geometry are correct (the F24's
> 16 + 8 layout is pinned from a real register dump), but on a two-node Thunderbolt bus the
> device advertises S400 in its Self-ID and then acknowledges nothing at that speed. The
> DICE section read times out and the device never reaches CoreAudio, while the app's
> standalone DICE Report — which transmits at the slower compatibility default — reads the
> same registers fine. A fix that clamps the advertised link speed with observed evidence
> landed on `main` in [#137](https://github.com/mrmidi/ASFireWire/pull/137) and passed
> host tests. It is absent from `v0.3.0`; no successful F24 hardware retest is recorded yet.

### Recognized but not enabled

Audio is intentionally disabled for these on current `main`. Most need a stream layout
captured from real hardware.

| Device | Why not enabled |
|---|---|
| Focusrite Saffire Pro 26 | Stream layout not captured |
| Focusrite Saffire Pro 40 TCD3070 | Different chip from the original Pro 40, and it has no TCAT extension — its stream format needs a supplied rate-mode table, not a register read |
| Focusrite Liquid Saffire 56 | Identity known; profile work not landed |
| PreSonus StudioLive 16.4.2 | FireWire channel count differs from the 16.0.2 |
| PreSonus StudioLive 32.4.2 | FireWire channel count differs from the 16.0.2 |
| Alesis iO14 / iO26 | Identity known; stream layout not captured |
| MOTU 896HD | Chunk layout not confirmed against hardware |
| MOTU Traveler | Chunk layout not confirmed against hardware |
| MOTU 8pre | Chunk layout not confirmed against hardware |
| Mackie Onyx 1640i (both runs) | Identity known; geometry not captured |
| Mackie Onyx Blackbird | Identity known; geometry not captured |
| Mackie Onyx 1200F | Identity known; geometry not captured |
| Weiss ADC2 | Identity known; needs a verified stream/clock trace |
| Weiss Vesta | Identity known; needs a verified stream/clock trace |
| Weiss DAC2 / Minerva | Identity known; needs a verified stream/clock trace |
| Weiss AFI1 | Identity known; needs a verified stream/clock trace |
| Weiss DAC202 | Identity known; needs a verified stream/clock trace |
| Weiss Maya | Identity known; needs a verified stream/clock trace |
| Weiss MAN301 | Identity known; needs a verified stream/clock trace |

All Weiss models are DICE/TCAT (vendor ID `0x001c6a`). The driver identifies them by name
already — enabling audio needs a stream/clock trace from the specific model.

**If you own one of these**, a short register capture from the ASFW app is usually all
that's needed to add support — please
[open an issue](https://github.com/mrmidi/ASFireWire/issues).

---

## DV camcorders (IEC 61883-2)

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

| Device | Status | Verified by | Notes |
|---|---|---|---|
| Nikon Coolscan 9000 (LS-9000) | Works | Contributor ([@mhellevang](https://github.com/mhellevang)) | Film scanner; the device the HBA was developed against. Scanning verified in VueScan, including sleep/wake and unplug/re-plug |
| Nikon Coolscan 4000 (LS-4000) | Works | Contributor ([@mhellevang](https://github.com/mhellevang)) | Plug and play — no modifications needed. Scanned at 2000 dpi in VueScan |
| Nikon Coolscan 8000 | Should work | Contributor ([@mhellevang](https://github.com/mhellevang)) | VueScan should detect it |

---

## Requested / not supported

Tracked as feature requests, not currently implemented:

| Device / family | Issue |
|---|---|
| RATOC FR1SX FireWire-to-SCSI converter | [#44](https://github.com/mrmidi/ASFireWire/issues/44) |
| iPod (FireWire) | [#34](https://github.com/mrmidi/ASFireWire/issues/34) |
| Tascam protocol family | [#81](https://github.com/mrmidi/ASFireWire/issues/81) — the MOTU half of this issue is done; see the 828mkII and UltraLite rows above |

---

## Adding your report

Include:

1. **Release tag or commit** you tested (e.g. `v0.3.1` or a PR commit)
2. **Mac model and macOS version**
3. **FireWire chain** — adapters or card, in order
4. **Result**, specifically — vague "partial" isn't actionable:
   - `Works` — enumerates, publishes a CoreAudio device, plays and captures cleanly
   - `Plays, but …` — e.g. dropouts after ~2 min, clicks at 44.1 kHz only, capture silent
   - `Enumerates, no audio device` — appears on the bus but never publishes to CoreAudio
   - `Not detected` — nothing on the bus

For DICE/TCAT interfaces, attach a device report as well — see
[[Reporting Issues|Reporting-Issues]].

This page tracks state; the [issue tracker](https://github.com/mrmidi/ASFireWire/issues)
tracks fixes. Please do both.
