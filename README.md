# Roon upsampling filters (SRC + convolution)

Long, linear-phase, Gaussian-windowed sinc reconstruction filters for **Roon's convolution
engine**, designed to run **after Roon's own sample rate conversion** at 705.6 / 768 kHz.
The aim is HQPlayer-style upsampling (similar in spirit to poly-sinc-gauss) entirely inside Roon,
for any Roon Ready endpoint.

The filters were designed against the **measured** impulse response of Roon's SRC. The full
chain was then verified on a bit-exact loopback capture of Roon's output: the passband matches the
computed cascade within 0.0000 dB, and the stopband sits at 140–148 dB, the floor of the 32-bit
integer output.

## Required Roon settings (DSP Engine of the zone)

| Setting | Value |
|---|---|
| Headroom Management | **−3.5 dB** (the filters produce intersample peaks up to +3.01 dBFS) |
| Sample Rate Conversion | **Precise, Linear Phase**, to the max rate in each family: 44.1k family → **705.6 kHz**, 48k family → **768 kHz** |
| Convolution | load **one** zip from `filters/` |

The zip holds one filter per output rate, `<name>_705600.wav` and `<name>_768000.wav`, as
stereo float64 WAV with a convolver `.cfg` file. Roon picks the file by the rate **after** SRC.
CD and hi-res sources therefore share the same filter, which is intended: Precise is flat up to
about 0.45 × source rate.

The `_precise` suffix in each file name names the Roon SRC filter the convolution was designed
for. Use these zips with **Precise, Linear Phase**.

For DACs limited to 384 kHz or slower servers, see the [352.8 / 384 kHz fallback](#fallback-3528--384-khz).

## Filters

Gaussian-windowed sinc, except `equilibre_kaiser`. The values below are for the 44.1k family;
the 48k family is the same filter scaled by 48/44.1. Cascade = Roon Precise SRC × filter.
Pre-ringing is the time before the peak during which the envelope is above −100 dB.

| Zip | Character | Passband → stop | Taps @705.6k | −3 dB (CD / hi-res) | Pre-ringing (CD) |
|---|---|---|---|---|---|
| *Precise alone (reference)* | | | – | 20.80 kHz / – | 1.42 ms |
| `doux` (soft) | wide transition, gentle top end | 19 → 22.05 kHz | 4 761 | 20.35 / 20.37 kHz | 2.11 ms |
| `equilibre` (balanced) | default choice | 20 → 22.05 kHz | 7 083 | 20.74 / 20.92 kHz | 2.85 ms |
| `raide` (steep) | narrow transition | 21 → 22.05 kHz | 13 827 | 20.80 / 21.47 kHz | 4.00 ms |
| `gauss_long` | −300 dB at 22.05 kHz | 20 → 22.05 kHz | 14 585 | 20.78 / 20.95 kHz | 3.87 ms |
| `equilibre_kaiser` | Kaiser window, for comparison | 20 → 22.05 kHz | 3 551 | 20.71 / 20.88 kHz | 2.22 ms |

Each zip has a plot with the same name (`filters/equilibre_precise.png` for `equilibre_precise.zip`, etc.) at
705.6 kHz. It shows the filter alone and its cascade with Precise for 44.1 / 88.2 / 176.4 kHz
sources: full response, transition, passband, impulse, step, and pre- and post-ringing in dB. Plot
labels are in French: *FIR seul* = filter alone, *Bande passante* = passband, *RI* = impulse
response, *échelon* = step.

All filters are fully attenuated at the source Nyquist (22.05 / 24 kHz): at least 208 dB in
cascade for CD and at least 150 dB for hi-res, the 300 dB of `gauss_long` being theoretical.
Processing speed reported on the author's Roon server: about 10x with `equilibre`, and about 5x
with `gauss_long` plus parametric EQ.

## Fallback: 352.8 / 384 kHz

`fallback-352k/` contains the same five filters designed for 352.8 kHz (44.1k family) and
384 kHz (48k family), as `<name>_352800.wav` and `<name>_384000.wav`.

**When to use it**
- your DAC or endpoint accepts at most 352.8 / 384 kHz PCM;
- Roon's processing speed is too low with the 705.6 / 768 kHz set (below about 1.5x).

**Settings.** As above, except that the Sample Rate Conversion targets **352.8 kHz** (44.1k
family) and **384 kHz** (48k family). Load the `_352k` zip of your choice, for example
`equilibre_precise_352k.zip`.

**What changes**

| Zip | Taps @352.8k | Taps @705.6k |
|---|---|---|
| `doux_352k` | 2 381 | 4 761 |
| `equilibre_352k` | 3 543 | 7 083 |
| `raide_352k` | 6 915 | 13 827 |
| `gauss_long_352k` | 7 293 | 14 585 |
| `equilibre_kaiser_352k` | 1 777 | 3 551 |

- **Same filter.** Each filter has the same passband, transition, attenuation and duration in
  milliseconds, so the same pre-ringing. It just has half the taps, and needs roughly half the
  CPU.
- **The DAC does the rest.** Above 352.8 / 384 kHz, the DAC's own oversampling filter takes over
  the last step. It only acts above about 176 kHz, far from the audio band, where our filter has
  already removed all images of the source.

The `_precise_352k.png` plots show the filter alone, at 352.8 kHz.

**Not verified.** The design is identical, but these files were not checked on the measurement
bench, because Roon's SRC was only captured at 705.6 / 768 kHz. Precise measured as the same
prototype scaled to the source rate at every ratio tested, so the cascade is expected to match the
table above. It has not been measured.

## Notes and limitations

- **CD band edge.** For CD sources, Roon's Precise SRC still shapes the top of the band
  (−0.02 dB at 20 kHz, −6 dB at 21 kHz) before the convolution. The cascade response is shown
  above. Hi-res sources get the designed filter exactly.
- **Not HQPlayer.** These are not HQPlayer filters, and no HQPlayer data was used. `gauss_long`
  follows the only public spec of poly-sinc-gauss-long ("flat to 20 kHz, −300 dB by 22.05 kHz",
  J. Laako on the Roon forum). Its exact shape is our own. HQPlayer's modulators and dithers have
  no equivalent here.
- **Smooth SRC.** These zips were designed for Precise. "Smooth, Linear Phase" also works with
  them, but it is already −2.6 dB at 20 kHz for CD sources, so the cascade differs from the table.

## Test signal

[`test-signals/`](test-signals/) has a 44.1 kHz null test file: noise, sweep, impulses, tone
bursts and intersample peaks. Use it to compare this chain against another upsampler.

## License

[CC BY 4.0](LICENSE): free to use, share and modify, with attribution.
