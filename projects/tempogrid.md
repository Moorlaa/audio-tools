# TempoGrid

TempoGrid reads a DAW's tempo and displays musical durations in milliseconds. Straight, dotted and triplet values sit beside an offbeat offset; clicking a value copies the number for use in another effect.

![TempoGrid interface at 120 BPM](../assets/tempogrid.png)

The utility passes audio unchanged, reports the host's available timing information and clearly identifies when the latest tempo data was received. Musical divisions, meter and fractional BPM remain consistent throughout the display and copied values.

## Engineering and verification

The product is a C++/JUCE Universal macOS VST3. On 27 November 2026, its mathematical suite was freshly compiled and passed. It checks known cases, fractional tempos, note variants, meter handling, invalid inputs and inverse recovery of tempo.

The existing host suite scanned and instantiated the compiled VST3, constructed its editor, exercised state serialization and restoration, and verified bit-identical audio at four host tempos on Apple Silicon. The installed version 1.0.0 bundle contains both Intel and Apple Silicon binaries and passed signature-integrity verification.
