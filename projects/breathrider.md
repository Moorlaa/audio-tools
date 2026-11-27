# BreathRider and BreathRider Studio

BreathRider is a real-time breath-reduction plug-in. BreathRider Studio is a separate offline editor with breath, sibilance and vocal-level stages, a waveform view, editable events and saved analysis settings.

The Studio workflow keeps automatic analysis reviewable: detected regions can be adjusted or bypassed, and manual edits survive re-analysis. Vocal riding also supports an aligned backing reference for decisions made in the context of a mix.

## Engineering work

C++ and JUCE provide the processing and interface. My work joins local ONNX inference to an editable audio application: analysis results become events with independent boundaries, fades, reduction and bypass settings. Studio supports both full-band and spectral event processing, plus vocal-level automation in the context of an aligned backing reference.

Analysis and preview rendering run as background jobs using snapshots of the audio and current settings. Completed analysis is reconciled with manual edits. Undo/redo and saved project data keep event decisions recoverable across edits and sessions. Native decoding and an isolated compressed-file fallback support the file-import path.

The real-time BreathRider product has a separate execution model: lookahead, smoothed gain changes, mono/stereo bus handling and host latency reporting. Keeping it distinct from the whole-file Studio analyzer lets each product expose controls appropriate to its workflow.

## Verified on 27 November 2026

The real-time core test was freshly compiled from current source and passed. The existing Studio engine suite was rerun and passed, including targeted checks for direct-vocal activity and effect-tail handling.

The local Studio RC4 app reports version 1.3.0; the real-time VST3 reports 0.1.1. Both Apple Silicon bundles passed signature-integrity checks. These are local development builds.

