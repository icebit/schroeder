# schroeder

Schroeder-style reverb plugin written with JUCE. Eight parallel feedback comb filters with randomised delay times, followed by four series allpass filters for diffusion.

## Controls

- **Size**: average comb delay (5–200 ms)
- **Spread**: how far each comb's delay varies from that average
- **Feedback**: comb feedback gain, which sets the decay time
- **Mix**: dry/wet

## Building

Open `delay.jucer` in Projucer, export for your IDE and build. Needs JUCE 8 with the `juce_dsp` module.

## References

- M. R. Schroeder, "Natural Sounding Artificial Reverberation", JAES, 1962
- J. O. Smith, [Physical Audio Signal Processing](https://ccrma.stanford.edu/~jos/pasp/)
