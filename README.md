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

## Copies of FUPlayer and Aura Engine filters

[`copies/`](copies/) holds Roon versions of 32 upsampling filters from two other players, each with a
PDF sheet of the same name (response, ringing, metrics, null test). Each convolution corrects Roon's
measured SRC so that SRC + convolution gives the response of the original filter.

Only copies with a 100 % fidelity index are included: the difference from the original, phase and
images included, is −120 dB or less relative to a pink-noise source, at the worst conversion. The
*Difference* column gives that value.

**These are predictions.** They are computed from the measured SRC and the convolution. Roon's actual
output has not been captured for these copies.

**Settings.** They differ from those above. The [Roon setup guide](copies/Roon-setup-guide.pdf) (PDF) explains them step by step:

| Setting | Value |
|---|---|
| Sample Rate Conversion | **Custom**: 44.1 → 705.6 kHz, 48 → 768 kHz, 88.2 and 176.4 → 352.8 kHz, 96 and 192 → 384 kHz |
| SRC filter | the one in the *Roon SRC* column, **Linear Phase** (also the `_precise` / `_smooth` suffix of the zip); no other |
| Headroom Management | the value in the *Headroom* column |

At 176.4 and 192 kHz, Roon reuses the convolution made for 88.2 and 96 kHz, so the index does not cover
those two rates.

If your DAC stops at 352.8 / 384 kHz, use the [`_352k` versions](#copies-for-dacs-limited-to-3528--384-khz) instead.

### FUPlayer

From [FUPlayer](https://github.com/horseman777777-sketch/FUPlayer), with its default settings (single stage, automatic length).

| Zip | Filter | Roon SRC | Headroom | Difference | Sheet |
|---|---|---|---|---|---|
| [`fup_kaiser-compact_precise`](copies/fuplayer/fup_kaiser-compact_precise.zip) | Kaiser compact, linear | Precise | −3.5 dB | −140 dB | [PDF](copies/fuplayer/fup_kaiser-compact_precise.pdf) |
| [`fup_kaiser-compact-mp_precise`](copies/fuplayer/fup_kaiser-compact-mp_precise.zip) | Kaiser compact, minimum | Precise | −5.5 dB | −134 dB | [PDF](copies/fuplayer/fup_kaiser-compact-mp_precise.pdf) |
| [`fup_kaiser-balanced_precise`](copies/fuplayer/fup_kaiser-balanced_precise.zip) | Kaiser balanced, linear | Precise | −3.5 dB | −127 dB | [PDF](copies/fuplayer/fup_kaiser-balanced_precise.pdf) |
| [`fup_kaiser-steep_smooth`](copies/fuplayer/fup_kaiser-steep_smooth.zip) | Kaiser steep, linear | Smooth | −3.5 dB | −204 dB | [PDF](copies/fuplayer/fup_kaiser-steep_smooth.pdf) |
| [`fup_kaiser-steep-ip_smooth`](copies/fuplayer/fup_kaiser-steep-ip_smooth.zip) | Kaiser steep, intermediate | Smooth | −5.5 dB | −209 dB | [PDF](copies/fuplayer/fup_kaiser-steep-ip_smooth.pdf) |
| [`fup_kaiser-steep-mp_smooth`](copies/fuplayer/fup_kaiser-steep-mp_smooth.zip) | Kaiser steep, minimum | Smooth | −6.0 dB | −183 dB | [PDF](copies/fuplayer/fup_kaiser-steep-mp_smooth.pdf) |
| [`fup_kaiser-very-steep_smooth`](copies/fuplayer/fup_kaiser-very-steep_smooth.zip) | Kaiser very steep | Smooth | −3.5 dB | −204 dB | [PDF](copies/fuplayer/fup_kaiser-very-steep_smooth.pdf) |
| [`fup_kaiser-extreme_smooth`](copies/fuplayer/fup_kaiser-extreme_smooth.zip) | Kaiser extreme | Smooth | −3.5 dB | −174 dB | [PDF](copies/fuplayer/fup_kaiser-extreme_smooth.pdf) |
| [`fup_gauss-compact_precise`](copies/fuplayer/fup_gauss-compact_precise.zip) | Gauss compact | Precise | −3.5 dB | −152 dB | [PDF](copies/fuplayer/fup_gauss-compact_precise.pdf) |
| [`fup_gauss-balanced_precise`](copies/fuplayer/fup_gauss-balanced_precise.zip) | Gauss balanced, linear | Precise | −3.5 dB | −206 dB | [PDF](copies/fuplayer/fup_gauss-balanced_precise.pdf) |
| [`fup_gauss-balanced-mp_precise`](copies/fuplayer/fup_gauss-balanced-mp_precise.zip) | Gauss balanced, minimum | Precise | −5.5 dB | −132 dB | [PDF](copies/fuplayer/fup_gauss-balanced-mp_precise.pdf) |
| [`fup_gauss-steep_precise`](copies/fuplayer/fup_gauss-steep_precise.zip) | Gauss steep, linear (default) | Precise | −3.5 dB | −208 dB | [PDF](copies/fuplayer/fup_gauss-steep_precise.pdf) |
| [`fup_gauss-steep-ip_precise`](copies/fuplayer/fup_gauss-steep-ip_precise.zip) | Gauss steep, intermediate | Precise | −6.0 dB | −204 dB | [PDF](copies/fuplayer/fup_gauss-steep-ip_precise.pdf) |
| [`fup_gauss-steep-mp_precise`](copies/fuplayer/fup_gauss-steep-mp_precise.zip) | Gauss steep, minimum | Precise | −5.0 dB | −141 dB | [PDF](copies/fuplayer/fup_gauss-steep-mp_precise.pdf) |
| [`fup_gauss-very-steep_smooth`](copies/fuplayer/fup_gauss-very-steep_smooth.zip) | Gauss very steep | Smooth | −3.5 dB | −194 dB | [PDF](copies/fuplayer/fup_gauss-very-steep_smooth.pdf) |
| [`fup_gauss-apodizing_precise`](copies/fuplayer/fup_gauss-apodizing_precise.zip) | Gauss apodizing, linear | Precise | −3.5 dB | −205 dB | [PDF](copies/fuplayer/fup_gauss-apodizing_precise.pdf) |
| [`fup_gauss-apodizing-mp_precise`](copies/fuplayer/fup_gauss-apodizing-mp_precise.zip) | Gauss apodizing, minimum | Precise | −5.0 dB | −170 dB | [PDF](copies/fuplayer/fup_gauss-apodizing-mp_precise.pdf) |
| [`fup_gauss-early_precise`](copies/fuplayer/fup_gauss-early_precise.zip) | Gauss early hi-res, linear | Precise | −3.5 dB | −179 dB | [PDF](copies/fuplayer/fup_gauss-early_precise.pdf) |
| [`fup_gauss-early-mp_precise`](copies/fuplayer/fup_gauss-early-mp_precise.zip) | Gauss early hi-res, minimum | Precise | −4.0 dB | −193 dB | [PDF](copies/fuplayer/fup_gauss-early-mp_precise.pdf) |
| [`fup_nuttall-compact_precise`](copies/fuplayer/fup_nuttall-compact_precise.zip) | Nuttall compact, linear | Precise | −3.5 dB | −133 dB | [PDF](copies/fuplayer/fup_nuttall-compact_precise.pdf) |
| [`fup_nuttall-compact-mp_precise`](copies/fuplayer/fup_nuttall-compact-mp_precise.zip) | Nuttall compact, minimum | Precise | −5.5 dB | −136 dB | [PDF](copies/fuplayer/fup_nuttall-compact-mp_precise.pdf) |
| [`fup_nuttall-balanced_precise`](copies/fuplayer/fup_nuttall-balanced_precise.zip) | Nuttall balanced, linear | Precise | −3.5 dB | −137 dB | [PDF](copies/fuplayer/fup_nuttall-balanced_precise.pdf) |
| [`fup_nuttall-balanced-mp_precise`](copies/fuplayer/fup_nuttall-balanced-mp_precise.zip) | Nuttall balanced, minimum | Precise | −5.5 dB | −134 dB | [PDF](copies/fuplayer/fup_nuttall-balanced-mp_precise.pdf) |
| [`fup_nuttall-steep_smooth`](copies/fuplayer/fup_nuttall-steep_smooth.zip) | Nuttall steep, linear | Smooth | −3.5 dB | −140 dB | [PDF](copies/fuplayer/fup_nuttall-steep_smooth.pdf) |
| [`fup_nuttall-steep-mp_smooth`](copies/fuplayer/fup_nuttall-steep-mp_smooth.zip) | Nuttall steep, minimum | Smooth | −5.5 dB | −142 dB | [PDF](copies/fuplayer/fup_nuttall-steep-mp_smooth.pdf) |
| [`fup_blackman-nuttall-steep_smooth`](copies/fuplayer/fup_blackman-nuttall-steep_smooth.zip) | Blackman-Nuttall steep, linear | Smooth | −3.5 dB | −131 dB | [PDF](copies/fuplayer/fup_blackman-nuttall-steep_smooth.pdf) |
| [`fup_blackman-nuttall-steep-mp_smooth`](copies/fuplayer/fup_blackman-nuttall-steep-mp_smooth.zip) | Blackman-Nuttall steep, minimum | Smooth | −5.5 dB | −134 dB | [PDF](copies/fuplayer/fup_blackman-nuttall-steep-mp_smooth.pdf) |
| [`fup_halfband-compact_smooth`](copies/fuplayer/fup_halfband-compact_smooth.zip) | Half-band compact | Smooth | −3.5 dB | −148 dB | [PDF](copies/fuplayer/fup_halfband-compact_smooth.pdf) |
| [`fup_halfband-steep_smooth`](copies/fuplayer/fup_halfband-steep_smooth.zip) | Half-band steep | Smooth | −3.5 dB | −184 dB | [PDF](copies/fuplayer/fup_halfband-steep_smooth.pdf) |

### Aura Engine

From the 5k filter pack of [Aura Engine](https://github.com/ToxaDev/aura-engine). **Noncommercial use only**, see [License](#license).

| Zip | Filter | Roon SRC | Headroom | Difference | Sheet |
|---|---|---|---|---|---|
| [`aura_5k-linear_smooth`](copies/aura/aura_5k-linear_smooth.zip) | Aura 5k · linear phase | Smooth | −3.5 dB | −213 dB | [PDF](copies/aura/aura_5k-linear_smooth.pdf) |
| [`aura_5k-minimum_smooth`](copies/aura/aura_5k-minimum_smooth.zip) | Aura 5k · minimum phase | Smooth | −6.0 dB | −207 dB | [PDF](copies/aura/aura_5k-minimum_smooth.pdf) |
| [`aura_5k-tfs_smooth`](copies/aura/aura_5k-tfs_smooth.zip) | Aura 5k · TFS Phase (Aura's default setting) | Smooth | −6.0 dB | −165 dB | [PDF](copies/aura/aura_5k-tfs_smooth.pdf) |

`aura_5k-tfs` copies the intended TFS response. Aura itself plays a version truncated to 5000 taps, which
differs from it by about −57 to −63 dB; the null test in its PDF shows that difference.

### Copies for DACs limited to 352.8 / 384 kHz

The same 32 filters, computed again for lower output rates, with the same 100 % criterion. Headroom and SRC filter
are used as above, but the **Custom** conversion rates are different:

| Source | Convert to |
|---|---|
| 44.1 / 48 kHz | **352.8 / 384 kHz** |
| 88.2 / 96 kHz | **176.4 / 192 kHz** |
| 176.4 / 192 kHz | no change |

Do not send 88.2 or 96 kHz sources to 352.8 / 384 kHz with these zips: they would get the CD filter, which boosts by up to
about 6 dB near 21 to 23 kHz to make up for Roon's SRC. Sources at 176.4 and 192 kHz are not covered by the index: they stay flat up to
20 kHz, with a similar boost near 42 to 46 kHz.

| Zip | Filter | Roon SRC | Headroom | Difference | Sheet |
|---|---|---|---|---|---|
| [`fup_kaiser-compact_precise_352k`](copies/fuplayer/352k/fup_kaiser-compact_precise_352k.zip) | Kaiser compact, linear | Precise | −3.5 dB | −129 dB | [PDF](copies/fuplayer/352k/fup_kaiser-compact_precise_352k.pdf) |
| [`fup_kaiser-compact-mp_precise_352k`](copies/fuplayer/352k/fup_kaiser-compact-mp_precise_352k.zip) | Kaiser compact, minimum | Precise | −5.5 dB | −129 dB | [PDF](copies/fuplayer/352k/fup_kaiser-compact-mp_precise_352k.pdf) |
| [`fup_kaiser-balanced_precise_352k`](copies/fuplayer/352k/fup_kaiser-balanced_precise_352k.zip) | Kaiser balanced, linear | Precise | −3.5 dB | −154 dB | [PDF](copies/fuplayer/352k/fup_kaiser-balanced_precise_352k.pdf) |
| [`fup_kaiser-steep_smooth_352k`](copies/fuplayer/352k/fup_kaiser-steep_smooth_352k.zip) | Kaiser steep, linear | Smooth | −3.5 dB | −204 dB | [PDF](copies/fuplayer/352k/fup_kaiser-steep_smooth_352k.pdf) |
| [`fup_kaiser-steep-ip_smooth_352k`](copies/fuplayer/352k/fup_kaiser-steep-ip_smooth_352k.zip) | Kaiser steep, intermediate | Smooth | −5.5 dB | −207 dB | [PDF](copies/fuplayer/352k/fup_kaiser-steep-ip_smooth_352k.pdf) |
| [`fup_kaiser-steep-mp_smooth_352k`](copies/fuplayer/352k/fup_kaiser-steep-mp_smooth_352k.zip) | Kaiser steep, minimum | Smooth | −6.0 dB | −157 dB | [PDF](copies/fuplayer/352k/fup_kaiser-steep-mp_smooth_352k.pdf) |
| [`fup_kaiser-very-steep_smooth_352k`](copies/fuplayer/352k/fup_kaiser-very-steep_smooth_352k.zip) | Kaiser very steep | Smooth | −3.5 dB | −201 dB | [PDF](copies/fuplayer/352k/fup_kaiser-very-steep_smooth_352k.pdf) |
| [`fup_kaiser-extreme_smooth_352k`](copies/fuplayer/352k/fup_kaiser-extreme_smooth_352k.zip) | Kaiser extreme | Smooth | −3.5 dB | −193 dB | [PDF](copies/fuplayer/352k/fup_kaiser-extreme_smooth_352k.pdf) |
| [`fup_gauss-compact_precise_352k`](copies/fuplayer/352k/fup_gauss-compact_precise_352k.zip) | Gauss compact | Precise | −3.5 dB | −151 dB | [PDF](copies/fuplayer/352k/fup_gauss-compact_precise_352k.pdf) |
| [`fup_gauss-balanced_precise_352k`](copies/fuplayer/352k/fup_gauss-balanced_precise_352k.zip) | Gauss balanced, linear | Precise | −3.5 dB | −206 dB | [PDF](copies/fuplayer/352k/fup_gauss-balanced_precise_352k.pdf) |
| [`fup_gauss-balanced-mp_precise_352k`](copies/fuplayer/352k/fup_gauss-balanced-mp_precise_352k.zip) | Gauss balanced, minimum | Precise | −5.5 dB | −127 dB | [PDF](copies/fuplayer/352k/fup_gauss-balanced-mp_precise_352k.pdf) |
| [`fup_gauss-steep_precise_352k`](copies/fuplayer/352k/fup_gauss-steep_precise_352k.zip) | Gauss steep, linear (default) | Precise | −3.5 dB | −208 dB | [PDF](copies/fuplayer/352k/fup_gauss-steep_precise_352k.pdf) |
| [`fup_gauss-steep-ip_precise_352k`](copies/fuplayer/352k/fup_gauss-steep-ip_precise_352k.zip) | Gauss steep, intermediate | Precise | −6.0 dB | −200 dB | [PDF](copies/fuplayer/352k/fup_gauss-steep-ip_precise_352k.pdf) |
| [`fup_gauss-steep-mp_precise_352k`](copies/fuplayer/352k/fup_gauss-steep-mp_precise_352k.zip) | Gauss steep, minimum | Precise | −5.0 dB | −129 dB | [PDF](copies/fuplayer/352k/fup_gauss-steep-mp_precise_352k.pdf) |
| [`fup_gauss-very-steep_smooth_352k`](copies/fuplayer/352k/fup_gauss-very-steep_smooth_352k.zip) | Gauss very steep | Smooth | −3.5 dB | −193 dB | [PDF](copies/fuplayer/352k/fup_gauss-very-steep_smooth_352k.pdf) |
| [`fup_gauss-apodizing_precise_352k`](copies/fuplayer/352k/fup_gauss-apodizing_precise_352k.zip) | Gauss apodizing, linear | Precise | −3.5 dB | −203 dB | [PDF](copies/fuplayer/352k/fup_gauss-apodizing_precise_352k.pdf) |
| [`fup_gauss-apodizing-mp_precise_352k`](copies/fuplayer/352k/fup_gauss-apodizing-mp_precise_352k.zip) | Gauss apodizing, minimum | Precise | −5.0 dB | −164 dB | [PDF](copies/fuplayer/352k/fup_gauss-apodizing-mp_precise_352k.pdf) |
| [`fup_gauss-early_precise_352k`](copies/fuplayer/352k/fup_gauss-early_precise_352k.zip) | Gauss early hi-res, linear | Precise | −3.5 dB | −181 dB | [PDF](copies/fuplayer/352k/fup_gauss-early_precise_352k.pdf) |
| [`fup_gauss-early-mp_precise_352k`](copies/fuplayer/352k/fup_gauss-early-mp_precise_352k.zip) | Gauss early hi-res, minimum | Precise | −4.0 dB | −179 dB | [PDF](copies/fuplayer/352k/fup_gauss-early-mp_precise_352k.pdf) |
| [`fup_nuttall-compact_precise_352k`](copies/fuplayer/352k/fup_nuttall-compact_precise_352k.zip) | Nuttall compact, linear | Precise | −3.5 dB | −133 dB | [PDF](copies/fuplayer/352k/fup_nuttall-compact_precise_352k.pdf) |
| [`fup_nuttall-compact-mp_precise_352k`](copies/fuplayer/352k/fup_nuttall-compact-mp_precise_352k.zip) | Nuttall compact, minimum | Precise | −5.5 dB | −132 dB | [PDF](copies/fuplayer/352k/fup_nuttall-compact-mp_precise_352k.pdf) |
| [`fup_nuttall-balanced_precise_352k`](copies/fuplayer/352k/fup_nuttall-balanced_precise_352k.zip) | Nuttall balanced, linear | Precise | −3.5 dB | −136 dB | [PDF](copies/fuplayer/352k/fup_nuttall-balanced_precise_352k.pdf) |
| [`fup_nuttall-balanced-mp_precise_352k`](copies/fuplayer/352k/fup_nuttall-balanced-mp_precise_352k.zip) | Nuttall balanced, minimum | Precise | −5.5 dB | −132 dB | [PDF](copies/fuplayer/352k/fup_nuttall-balanced-mp_precise_352k.pdf) |
| [`fup_nuttall-steep_smooth_352k`](copies/fuplayer/352k/fup_nuttall-steep_smooth_352k.zip) | Nuttall steep, linear | Smooth | −3.5 dB | −139 dB | [PDF](copies/fuplayer/352k/fup_nuttall-steep_smooth_352k.pdf) |
| [`fup_nuttall-steep-mp_smooth_352k`](copies/fuplayer/352k/fup_nuttall-steep-mp_smooth_352k.zip) | Nuttall steep, minimum | Smooth | −5.5 dB | −141 dB | [PDF](copies/fuplayer/352k/fup_nuttall-steep-mp_smooth_352k.pdf) |
| [`fup_blackman-nuttall-steep_smooth_352k`](copies/fuplayer/352k/fup_blackman-nuttall-steep_smooth_352k.zip) | Blackman-Nuttall steep, linear | Smooth | −3.5 dB | −129 dB | [PDF](copies/fuplayer/352k/fup_blackman-nuttall-steep_smooth_352k.pdf) |
| [`fup_blackman-nuttall-steep-mp_smooth_352k`](copies/fuplayer/352k/fup_blackman-nuttall-steep-mp_smooth_352k.zip) | Blackman-Nuttall steep, minimum | Smooth | −5.5 dB | −129 dB | [PDF](copies/fuplayer/352k/fup_blackman-nuttall-steep-mp_smooth_352k.pdf) |
| [`fup_halfband-compact_smooth_352k`](copies/fuplayer/352k/fup_halfband-compact_smooth_352k.zip) | Half-band compact | Smooth | −3.5 dB | −134 dB | [PDF](copies/fuplayer/352k/fup_halfband-compact_smooth_352k.pdf) |
| [`fup_halfband-steep_smooth_352k`](copies/fuplayer/352k/fup_halfband-steep_smooth_352k.zip) | Half-band steep | Smooth | −3.5 dB | −184 dB | [PDF](copies/fuplayer/352k/fup_halfband-steep_smooth_352k.pdf) |

Aura Engine (**noncommercial use only**):

| Zip | Filter | Roon SRC | Headroom | Difference | Sheet |
|---|---|---|---|---|---|
| [`aura_5k-linear_smooth_352k`](copies/aura/352k/aura_5k-linear_smooth_352k.zip) | Aura 5k · linear phase | Smooth | −3.5 dB | −208 dB | [PDF](copies/aura/352k/aura_5k-linear_smooth_352k.pdf) |
| [`aura_5k-minimum_smooth_352k`](copies/aura/352k/aura_5k-minimum_smooth_352k.zip) | Aura 5k · minimum phase | Smooth | −5.5 dB | −203 dB | [PDF](copies/aura/352k/aura_5k-minimum_smooth_352k.pdf) |
| [`aura_5k-tfs_smooth_352k`](copies/aura/352k/aura_5k-tfs_smooth_352k.zip) | Aura 5k · TFS Phase (Aura's default setting) | Smooth | −5.5 dB | −164 dB | [PDF](copies/aura/352k/aura_5k-tfs_smooth_352k.pdf) |

## Notes and limitations

- **CD band edge.** For CD sources, Roon's Precise SRC still shapes the top of the band
  (−0.02 dB at 20 kHz, −6 dB at 21 kHz) before the convolution. The cascade response is shown
  above. Hi-res sources get the designed filter exactly.
- **Not HQPlayer.** These are not HQPlayer filters, and no HQPlayer data was used. `gauss_long`
  follows the only public spec of poly-sinc-gauss-long ("flat to 20 kHz, −300 dB by 22.05 kHz",
  J. Laako on the Roon forum). Its exact shape is our own. HQPlayer's modulators and dithers have
  no equivalent here.
- **Smooth SRC.** The zips in `filters/` and `fallback-352k/` were designed for Precise. "Smooth, Linear Phase" also works with
  them, but it is already −2.6 dB at 20 kHz for CD sources, so the cascade differs from the table.

## Test signal

[`test-signals/`](test-signals/) has a 44.1 kHz null test file: noise, sweep, impulses, tone
bursts and intersample peaks. Use it to compare this chain against another upsampler.

## License

[CC BY 4.0](LICENSE): free to use, share and modify, with attribution. This does not apply to `copies/`:

- `copies/fuplayer/`: [MIT](copies/fuplayer/LICENSE), copyright (c) 2026 FUPlayer contributors.
- `copies/aura/`: [PolyForm Noncommercial 1.0.0](copies/aura/LICENSE).
  Required Notice: Copyright (c) 2026 ToxaDev (https://github.com/ToxaDev/aura-engine)
