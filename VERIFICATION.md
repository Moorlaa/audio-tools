# Verification record

Run date: 27 November 2026. Platform: Apple Silicon macOS.

| Product | Freshly compiled from current source | Existing test executable or script rerun |
| --- | --- | --- |
| CantaMIDI V1 | Synthetic three note transcription and MIDI export: passed | N/A |
| CantaMIDI V2 | Parser, editing workflow, synthetic transcription and MIDI export: passed | Python frame stitching alignment check: passed |
| PILC / PILC Clipper | Five focused DSP suites: passed | N/A |
| BreathRider | Core processing suite: passed | N/A |
| BreathRider Studio | N/A | Engine suite: passed |
| RingClip | Five numerical DSP suites: passed | Compiled VST3 discovery, audio, state and editor: passed |
| TempoGrid | Numerical timing suite: passed | Compiled VST3 discovery, audio, state and editor: passed |
| Transient Lab MB / Spectral | N/A | Six DSP groups: passed |

The CantaMIDI smoke input is a constructed phrase containing A4, C5 and E5; both versions returned those three MIDI pitches and exported MIDI. The V2 parser checks include semitone movement, repeated pitches, vibrato and short voicing dropouts. Editing checks verify reversible key and timing changes, preservation of manual corrections and decimal tempo metadata.

The twelve current source C++ suites cover clipping, level matching, output protection, transient shaping, modulation, timing calculations and breath processing. RingClip and TempoGrid were also exercised through their compiled VST3 interfaces, including audio processing, state serialization and restoration, and editor construction.

Local signature integrity checks passed for the CantaMIDI V1/V2 apps, BreathRider Studio RC4, and the PILC, PILC Clipper, BreathRider, RingClip, TempoGrid and Transient Lab VST3 bundles.
