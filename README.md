# Audio tools

Native audio editors and real time plugins by Matteo Orlandin, supported by numerical DSP tests and compiled host checks.

I build these tools around recording and production problems I encounter in my own work. My work spans processing engines, native interfaces, local inference integration, musical editing and the plugin lifecycle.

The difficult part is making those pieces agree: audio paths must remain aligned as processing changes; background inference must respect manual edits; saved sessions must recall correctly; and the interface must report what the processor is actually doing. The case studies below describe how I handled those constraints and what I checked.

| Tool | Purpose | Product format |
| --- | --- | --- |
| [CantaMIDI V1 / V2](projects/cantamidi.md) | Turn a sung or hummed idea into editable MIDI | Two separate macOS apps |
| [PILC](projects/pilc.md) | Clipping, level matching and optional model based coloration | VST3 and standalone |
| [PILC Clipper](projects/pilc.md) | The digital clipping workflow in a smaller processor | VST3 and standalone |
| [BreathRider](projects/breathrider.md) | Controlled breath reduction during audio processing | VST3 and standalone |
| [BreathRider Studio](projects/breathrider.md) | Offline breath, sibilance and vocal level editing | macOS app |
| [RingClip](projects/ringclip.md) | Clipping with modulation driven by the audio | VST3, AU and standalone |
| [TempoGrid](projects/tempogrid.md) | Read host tempo and copy musical durations in milliseconds | Universal macOS VST3 |
| [Transient Lab MB](projects/transient-lab.md) | Transient and sustain control across one to four bands | VST3, AU and standalone |
| [Transient Lab Spectral](projects/transient-lab.md) | Spectral transient shaping | VST3, AU and standalone |

![RingClip application interface](assets/ringclip.png)

## Verification

On 27 November 2026, I recompiled and ran the focused CantaMIDI parser, editing and synthetic transcription checks; twelve current source C++ DSP and timing suites also passed. Existing RingClip and TempoGrid host suites loaded the compiled VST3 bundles and passed their audio, state and editor checks. The existing BreathRider Studio engine suite and all six Transient Lab DSP groups passed a separate rerun.

[Verification record](VERIFICATION.md): the checks cover numerical behavior, editable musical settings, MIDI export and compiled plugin integration. Each result identifies whether it came from a fresh compilation or an existing test executable.

## Availability

This repository presents development builds through selected application screenshots and engineering case studies. Source code and downloadable builds remain private.

The tools combine C++/JUCE audio processing with native Swift editing and local model inference. Each case study describes the product's purpose, interface and verified engineering work.

© 2026 Matteo Orlandin. All rights reserved. See [RIGHTS.md](RIGHTS.md).
