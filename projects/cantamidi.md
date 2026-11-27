# CantaMIDI V1 and V2

CantaMIDI is a native macOS app for getting a vocal sketch into a DAW without replaying the idea on a keyboard. Import or record a monophonic take, inspect the notes in a piano roll, edit timing and pitch, then export MIDI. A separate rhythm mode turns mouth percussion into fixed-pitch MIDI hits.

V1 and V2 are separate applications. V2 adds explicit key and decimal-BPM controls before or after analysis, reversible timing projection, preservation of manual pitch edits across key changes, and a revised note parser. The original V1 remains available locally.

## Engineering

Swift provides the desktop interface, audio I/O, note editing and MIDI export. Vocal pitch inference runs locally through RMVPE, a third-party model, with fallback analysis paths. The app separates transcription from the editor so that changing a musical setting does not require recording again.

## Verified on 27 November 2026

- Freshly compiled V2 parser tests passed synthetic cases covering semitone legato, repeated notes, vibrato, octave errors, short dropouts and silence.
- Freshly compiled editing tests passed decimal tempo, MIDI tempo metadata, key round trips, manual-edit preservation and restoration of played timing.
- Freshly compiled V1 and V2 smoke tests both transcribed a synthetic A4–C5–E5 phrase into those three MIDI pitches and wrote MIDI files.
- The separate RMVPE alignment check passed against a constructed timing reference.

The macOS development builds combine a native Swift app with a local Python inference environment. V1 and V2 have separate app bundles and preferences.
