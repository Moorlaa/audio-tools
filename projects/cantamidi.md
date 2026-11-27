# CantaMIDI V1 and V2

CantaMIDI is a native macOS app for getting a vocal sketch into a DAW without replaying the idea on a keyboard. Import or record a monophonic take, inspect the notes in a piano roll, edit timing and pitch, then export MIDI. A separate rhythm mode turns mouth percussion into fixed pitch MIDI hits.

V1 and V2 are separate applications. V2 adds explicit key and decimal BPM controls before or after analysis, reversible timing projection, preservation of manual pitch edits across key changes, and a revised note parser. The original V1 remains available locally.

## Engineering work

My work covers the native Swift application, capture/import path, integration of local RMVPE inference, musical editing and MIDI interchange. Transcription runs away from the interface thread, and completed background jobs are checked before updating the active take. Native analysis paths provide alternatives to the model backed engine.

V2 treats detected notes, manual corrections and musical projection as distinct concerns. Key and timing changes can be reversed without progressively altering the original transcription; hand edited notes retain their corrections. Cached rhythmic analysis supports changes to BPM and grid without repeating onset detection.

The MIDI writer carries tempo and key metadata into the exported file and handles note event ordering at shared timestamps. The export preserves those musical choices for the receiving DAW.

## Verified on 27 November 2026

1. Freshly compiled V2 parser tests passed synthetic cases covering semitone legato, repeated notes, vibrato, octave errors, short dropouts and silence.
2. Freshly compiled editing tests passed decimal tempo, MIDI tempo metadata, key round trips, manual edit preservation and restoration of played timing.
3. Freshly compiled V1 and V2 smoke tests both transcribed a synthetic phrase containing A4, C5 and E5 into those three MIDI pitches and wrote MIDI files.
4. The separate RMVPE alignment check passed against a constructed timing reference.

The macOS development builds combine a native Swift app with a local Python inference environment. V1 and V2 have separate app bundles and preferences.
