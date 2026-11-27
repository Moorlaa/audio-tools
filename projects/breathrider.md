# BreathRider and BreathRider Studio

BreathRider is a real-time breath-reduction plug-in. BreathRider Studio is a separate offline editor with breath, sibilance and vocal-level stages, a waveform view, editable events and saved analysis settings.

The Studio workflow keeps automatic analysis reviewable: detected regions can be adjusted or bypassed, and manual edits survive re-analysis. Vocal riding also supports an aligned backing reference for decisions made in the context of a mix.

## Engineering

C++ and JUCE provide the processing and interface. Studio performs analysis away from the interface thread and integrates local ONNX inference from third-party models. The real-time product and offline editor share selected processing components but have different latency and workflow requirements.

## Verified on 27 November 2026

The real-time core test was freshly compiled from current source and passed. The existing Studio engine suite was rerun and passed, including targeted checks for direct-vocal activity and effect-tail handling.

The local Studio RC4 app reports version 1.3.0; the real-time VST3 reports 0.1.1. Both Apple Silicon bundles passed signature-integrity checks. These are local development builds.

