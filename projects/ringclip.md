# RingClip

RingClip is a clipping and sound-design processor with modulation driven by the audio. It offers several carrier choices, transient/body controls, parallel mix, output protection and separate clipping and protection meters.

![RingClip interface](../assets/ringclip.png)

The effect follows the material, with controls for clipping, modulation depth, transient emphasis and output level. The interface supports both subtle texture changes and deliberate distortion.

## Engineering and verification

RingClip uses C++/JUCE and has local VST3, AU and standalone builds. Five current-source numerical suites were freshly compiled and passed on 27 November 2026. They cover transfer properties, finite and bounded processing, stereo behavior and constructed modulation references.

The existing host suite also scanned and loaded the compiled VST3, constructed its editor, exercised state serialization and restoration, and processed audio across small and large negotiated blocks. The installed Apple Silicon development VST3 reports version 0.3.0 and passed signature-integrity verification.
