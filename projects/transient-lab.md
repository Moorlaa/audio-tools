# Transient Lab MB and Spectral

Transient Lab contains two separate C++/JUCE processors. MB provides one-to-four-band transient and sustain control. Spectral offers a different route to transient shaping through spectral analysis. Both have local AU, VST3 and standalone builds.

The engineering focus is keeping neutral behavior, stereo linking and timing measurable while exposing useful shaping controls. The two processors offer complementary approaches to controlling the attack and sustain of recorded material.

## Verification

On 27 November 2026, the existing DSP executable passed all six test groups again: crossover reconstruction, block-size and cutoff variation, neutral mono/stereo processing, aggressive automation, spectral timing and finite output, and stereo-linked gain with neutral difference monitoring.

The two development VST3 bundles report version 0.1.0, contain Apple Silicon binaries and passed signature-integrity verification. The DSP results come from rerunning the existing test executable, with multiband reconstruction evaluated against its filtered reference and spectral timing evaluated against its declared latency.
