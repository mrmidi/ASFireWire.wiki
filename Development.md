# Development

Developer-facing architecture notes, implementation contracts and testing
guidance for ASFireWire.

| Topic | Page |
| --- | --- |
| Audio hardware model, topology, state and UI projection | **[[Audio Semantics|Audio-Semantics]]** |
| Driver architecture and layer boundaries | [CLAUDE.md](https://github.com/mrmidi/ASFireWire/blob/main/CLAUDE.md) |
| Unified audio architecture design baseline | [AUAA.md](https://github.com/mrmidi/ASFireWire/blob/main/ADKVirtualAudioLab/AUAA.md) |
| Hardware-control implementation note | [Audio backend controls](https://github.com/mrmidi/ASFireWire/blob/main/documentation/AUDIO_BACKENDS_CONTROLS.md) |
| Hardware integration/tuning working draft | [Hardware integration draft](https://github.com/mrmidi/ASFireWire/blob/main/documentation/HARDWARE_AUDIO_INTEGRATION_DRAFT.md) |

The semantic model is deliberately kept separate from user installation and
troubleshooting documentation.  Start with [[Audio Semantics|Audio-Semantics]]
when adding or changing an audio-device integration.
