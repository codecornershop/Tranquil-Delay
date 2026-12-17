# Tranquil Delay

A simple, clean Delay VST3 built with JUCE.

I don't know who this is for just yet - every delay i've used kind of overcomplicates the process (which i most likely will do too as i continue to develop this).
This is a ridiculously simple delay. It just does the echo thing. It's meant to be an educational process for me but if it can be useful to someone, then why not?
Enjoy.

## Features
- Delay time 0.01-2.0 s
- Feedback 0-0.95, dry/wet mix
- Tempo Sync with 12 divisions
- Clear Buffer toggle

## Build
- Requires JUCE 7+
- Built using JUCE 9.0.1
- Tested on Arch Linux, GCC
- Open the Projucer file and export, or run `make` in the build folder (if you're on Linux)
- VST3 Tested; standalone not tested

## Architecture
- `PluginProcessor` - circular delay buffer, `LinearSmoothedValue` for delay time / feedback / dry-wet, tempo-sync math
- `PluginEditor` - manual parameter binding (sliders wired by hand, not via `AudioProcessorValueTreeState` attachments)
- `CustomLookAndFeel` - rotary knobs, buttons, labels

## Known Limitations
- State save only persists delay time, feedback, dry/wet - tempo sync, sync division, and clear buffer toggle reset on project reload
- "Clear buffer" zeroes the whole delay buffer inside `processBlock` (audio thread) - works, but not real time safe
- Buffer clear compares against the raw delay-time parameter, so it won't fire when the tempo sync division changes
- Mono/stereo only

## What I've learned so far
- The audio thread has a hard deadline. Work that can not be bounded - allocation, blocking, big memory writes - doesn't belong there. My clear buffer button does a large zero-fill inside `processBlock`; it works, but it's the wrong place for it.

## License
MIT (see LICENSE)

