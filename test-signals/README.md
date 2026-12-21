# Null test signal (44.1 kHz)

`nulltest_44100.wav` is a 65-second synthetic test file for comparing two upsampling chains
with a null test. For example, compare Roon SRC + convolution against another upsampler. It
covers what music alone rarely exercises:

- the transition band up to Nyquist;
- time-domain behaviour (pre- and post-ringing, phase);
- intersample peaks;
- low-level linearity.

- **Format:** WAV, 44.1 kHz, stereo, 24-bit PCM.
- **Levels:** −6 dBFS sample peak, except for the intersample-peak segments.
- **Dither:** continuous segments carry TPDF dither at 24-bit LSB level. Impulses, step and square
  waves are exact sample values.
- **Reproducible:** the noise uses a fixed seed, so the file is the same every time it is generated.

`nulltest_44100.json` gives the start and end of each segment, in seconds and in samples, so
the residual can be analysed segment by segment.

## Segments

Segments are separated by 1 s of silence. Two single impulses (0.5, i.e. −6 dBFS) serve as sync
markers for alignment: one at the start, the other just before the last segment.

| Time (s) | Segment | What it tests |
|---|---|---|
| 1.0 – 1.5 | Sync impulse | Alignment |
| 2.5 – 7.5 | White noise, full band, L/R uncorrelated | Transition band, aliasing, imaging (worst case) |
| 8.5 – 13.5 | Pink noise | Passband |
| 14.5 – 24.5 | Log sweep 10 Hz – 22 kHz | Frequency response up to Nyquist |
| 25.5 – 30.5 | Multitone, 31 log-spaced tones from 20 Hz to 20 kHz, plus 20.5 / 21 / 21.5 / 21.9 kHz | Passband ripple, top-octave behaviour |
| 31.5 – 33.5 | Impulses, alternating polarity, every 0.25 s | Pre- and post-ringing, phase |
| 34.5 – 35.4 | Step (0 → −12 dBFS → 0) | Step response, low-frequency behaviour |
| 36.4 – 38.2 | 100 Hz square bursts | Repeated sharp edges |
| 39.2 – 40.8 | 1 kHz square bursts | Repeated sharp edges |
| 41.8 – 44.2 | Tone bursts at 15, 19, 20 and 21 kHz, rectangular gating | Ringing near the cutoff |
| 45.2 – 47.6 | 50 ms noise bursts with hard onsets | Broadband transients |
| 48.6 – 50.6 | fs/4 sine at 45° phase, **0 dBTP** (samples at −3 dBFS) | Intersample peaks |
| 51.6 – 59.6 | 1 kHz at −90 dBFS for 3 s, then a fade to −120 dBFS | Low-level linearity |
| 60.6 – 61.1 | Sync impulse | Alignment, drift check |
| 62.1 – 64.1 | Same fs/4 sine, **+2.9 dBTP** (samples at −0.1 dBFS) | Headroom: clips unless the chain has ≥ 3 dB headroom |

The +2.9 dBTP segment clips if the chain has no headroom. With the **−3.5 dB Headroom Management**
recommended in the [main README](../README.md), it passes with about 0.6 dB of margin.

It comes last, after the closing sync impulse, because some players react to it by lowering
their gain for the rest of the track. HQPlayer Desktop, for example, dropped its output by 2.9 dB
from the start of this segment until the end of the file. Placed last, it cannot affect the
other segments.

## How to run a null test

1. Play the file through both chains at the same output rate, e.g. 705.6 kHz. Turn off volume
   leveling, EQ and any other DSP that differs between them.
2. Capture both outputs **bit-exact**: a digital loopback is ideal. With an analog capture, the
   result also includes the ADC and clock drift.
3. Align the two captures on the sync impulses, match their levels, and subtract them.
4. Look at the residual for each segment, using the JSON times scaled to the output rate:
   - residual mostly in the **noise / sweep / tone-burst** segments → the filters differ in the
     transition band;
   - residual concentrated on **impulses, steps and squares** → they differ in phase or timing;
   - residual in the **+2.9 dBTP** segment only → one chain clips.

[DeltaWave](https://deltaw.org) does steps 3 and 4 and plots the residual over time and frequency.
For bit-exact digital captures, cross-correlation followed by a plain subtraction is enough.

## License

[CC BY 4.0](../LICENSE), like the rest of this repository.
