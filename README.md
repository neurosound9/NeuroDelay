# NeuroDelay

A stereo delay (VST3): the dry signal never passes through any filter, all coloring happens inside the feedback loop. Free, non-commercial, part of the Neuro plugin family.

![NeuroDelay](NeuroDelay-screenshot.png)

## Features

- **STEREO / PING-PONG / MONO** modes, **SYNC** (1/32 up to 2 bars, with triplets and dotted notes) or **FREE** (1 ms to 4 s) time, separate or linked left and right.
- **FEEDBACK** up to 110 % with a soft limiter in the loop, **SATURATION**, **LOW CUT** and **HIGH CUT** in the loop, so every repeat gets darker and warmer like on a tape echo.
- **DUCK** lowers the repeats while the input plays, with a RELEASE control.
- Time changes glide smoothly (tape style), no clicks. Stopping the transport does not cut the tail.
- Graph of the repeats and a 6-second history of input, wet signal and ducking.
- At MIX = 0 the output is bit-identical to the input, zero latency. There is also a small hidden surprise at maximum feedback.

## Download

Get the latest build from the [Releases](../../releases) page: `NeuroDelay-VST3-win64-v0.1.0.zip`.
Unzip it and copy `NeuroDelay.vst3` to `C:\Program Files\Common Files\VST3\` (administrator rights needed), then rescan plugins in your DAW.

## Status

- Windows 64-bit, VST3 only. Version 0.1.0 is an early release.
- Native AAX for Pro Tools is not available yet (it needs Avid developer signing).
- The source code is not published.

## License

Free to use for personal and professional audio work, with no warranty. See [LICENSE.txt](LICENSE.txt). Built with JUCE and the VST3 SDK.
