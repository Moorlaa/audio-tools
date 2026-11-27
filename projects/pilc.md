# PILC and PILC Clipper

PILC combines a digital clipper with optional model-based coloration. PILC Clipper keeps the digital clipping workflow in a separate, lighter product. Both have explicit stage bypasses, output protection, gain-reduction meters and a transfer display.

![PILC interface in digital mode](../assets/pilc.png)

The production problem is straightforward: shape peaks and compare the result at a controlled level. The interface exposes level matching and the parts of the signal path that are active. The full product supports third-party Neural Amp Modeler captures alongside its digital processing mode.

## Engineering and verification

These are C++/JUCE VST3 and standalone products. On 27 November 2026, five focused suites were freshly compiled from the current source and passed: clipping behavior, level matching, output protection, transient shaping and the additional shaping module. The checks exercise finite output, numerical boundaries, timing behavior and sample-rate or block-size variation where applicable.

The installed PILC and PILC Clipper development VST3 bundles report version 0.3.0, contain Apple Silicon binaries and passed local signature-integrity verification.
