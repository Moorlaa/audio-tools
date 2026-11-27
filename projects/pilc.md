# PILC and PILC Clipper

PILC combines a digital clipper with optional model based coloration. PILC Clipper keeps the digital clipping workflow in a separate, lighter product. Both have explicit stage bypasses, output protection, gain reduction meters and a transfer display.

![PILC interface in digital mode](../assets/pilc.png)

The production problem is straightforward: shape peaks and compare the result at a controlled level. The interface exposes level matching and the parts of the signal path that are active. The full product supports third party Neural Amp Modeler captures alongside its digital processing mode.

## Engineering work

My work covers the processing path, host integration, metering and comparison workflow. Oversampled nonlinear processing and optional model inference introduce different timing requirements; dry/wet mixing, stage bypass and A/B references are aligned with the active processing chain. Loudness matched A/B keeps the reference available without changing the host's declared delay when switching comparison sides.

The processor prepares buffers and filter state before rendering, separates host latency notifications from the audio callback, and publishes meters across the audio/interface boundary. Versioned session recall preserves the behavior of older projects as processing options are added. The full and clip only products share the digital processing work while exposing different interfaces and dependencies.

## Verification

These are C++/JUCE VST3 and standalone products. On 27 November 2026, five focused suites were freshly compiled from the current source and passed: clipping behavior, level matching, output protection, transient shaping and the additional shaping module. The checks exercise finite output, transfer properties, neutral behavior and sample rate or block size variation where applicable.

The installed PILC and PILC Clipper development VST3 bundles report version 0.3.0, contain Apple Silicon binaries and passed local signature integrity verification.
