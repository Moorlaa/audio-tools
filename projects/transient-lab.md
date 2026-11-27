# Transient Lab MB and Spectral

Transient Lab contains two separate C++/JUCE processors. MB provides one-to-four-band transient and sustain control. Spectral offers a different route to transient shaping through spectral analysis. Both have local AU, VST3 and standalone builds.

The two processors offer complementary approaches to controlling the attack and sustain of recorded material. My work covers the DSP engines, crossover and timing integration, plug-in parameters and product interfaces.

## Engineering work

MB combines multiband shaping with per-band sustain compression. Its parallel paths are aligned, stereo gain decisions are linked, and neutral reconstruction is defined against the filter bank's correct reference. Moving a crossover is part of the processing contract, so automation is tested alongside static responses.

Spectral has a separate analysis and reconstruction path with latency reported to the host and aligned across dry, wet and difference monitoring. Both products support mono/stereo layouts, parameter automation and saved plug-in state. The engineering checks target reconstruction, timing and stereo behavior together.

## Verification

On 27 November 2026, the existing DSP executable passed all six test groups again: crossover reconstruction, block-size and cutoff variation, neutral mono/stereo processing, aggressive automation, spectral timing and finite output, and stereo-linked gain with neutral difference monitoring.

The two development VST3 bundles report version 0.1.0, contain Apple Silicon binaries and passed signature-integrity verification. The DSP results come from rerunning the existing test executable, with multiband reconstruction evaluated against its filtered reference and spectral timing evaluated against its declared latency.
