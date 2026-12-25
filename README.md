# NYM — Not Your Max

A stereo loudness processor for REAPER. Shape the attack, add harmonics and widen the sides with three knobs. A lookahead limiter catches the output peaks.

**[Download NYM.jsfx](https://raw.githubusercontent.com/vdvukhzhilov/not-your-max/main/NYM.jsfx)** · [Source](NYM.jsfx) · [MIT license](LICENSE)

![NYM running in REAPER with a two-color spectrum and gain reduction meters](docs/nym.png)

## Install

1. Save **NYM.jsfx**. If your browser opens the source, use **Save As** and keep the `.jsfx` extension.
2. In REAPER, choose **Options → Show REAPER resource path in explorer/finder**.
3. Put the file in **Effects**. Open the FX browser, refresh with **F5** and search for **NYM**.

The entire effect lives in one file. REAPER draws the artwork, knobs and meters at runtime. No installer, external images or additional libraries are required.

## Try it on a mix

Start with **Mix glue** in the top menu. Play the loudest section and gradually raise **Push**. If the snare starts to lose its attack, back off Push or trim **Output**. Use **Harmonics** to add texture and check **Dimension** in mono. The power button bypasses the whole processor, including the limiter.

The eight presets change only Push, Harmonics, Dimension, Focus and Character. Your gain settings and output ceiling stay in place.

| Control | What it does |
| --- | --- |
| Push | Blends fast peak and slower RMS compression with gain and soft clipping. |
| Harmonics | Drives a saturation stage. Choose **Pure** for a smooth curve, **Grit** for hard edges or **Warm** for asymmetry. |
| Dimension | Boosts the side signal above a gentle 155 Hz high-pass filter. The mid signal stays intact. |
| Focus | Tilts the balance around 1.05 kHz. Turn left for a darker sound or right for a brighter one. |
| Input / Output | Sets the level before processing and just before the limiter. |
| Out Max | Sets the output sample-peak ceiling in dBFS. The default is −1 dBFS. |
| Auto Match | Copies the highest input sample peak from roughly the last six seconds to Out Max, capped at 0 dBFS. Perceived loudness may still differ. |

Drag vertically or horizontally, or use the mouse wheel. Hold **Shift** for fine adjustment. Double-click a knob or fader to reset it.

## Read the display

New instances open in **Spectrum**. Hover over the graph to read the frequency and the smoothed change in level at that frequency. For example, **1.00 kHz / +6.0 dB** means the output is 6 dB louder near 1 kHz. The readout hides the difference when either signal falls below the graph’s range.

| Ink | Meaning |
| --- | --- |
| Teal | Input before the Input control. Its outer edge includes any hatched area. |
| Pink | Level added above the input. |
| Hatching | Level removed from the input. The light edge marks the lower output level. |

Click the graph to switch to **Waveform**. It compares smoothed positive and negative peaks over roughly 9.6 seconds using the same colors. Hover to read the time. Click again to return to Spectrum. Saved projects keep their selected display.

Both views compare the delay-aligned input with NYM’s output, including gain trims. The colors show changes in level. A phase shift alone can leave the spectrum unchanged. Read **IN** and **OUT** for sample peaks and **GR** for gain reduction.

## Quality settings

Open **OS** and choose **1×**, **2×** or **4×**. Only the nonlinear part of the signal runs at the higher rate. The default is **2×**. The gear opens the phase, stereo link and dither controls. Stop playback before changing oversampling or phase, since both affect the latency reported to REAPER.

<details>
<summary>Oversampling menu</summary>

![The OS menu with 2x selected](docs/oversampling.png)

</details>

Leave dither off during mixing. If you use NYM for final 16-bit or 24-bit quantization, avoid adding dither again in the render settings.

**Out Max limits sample peaks.** Inter-sample peaks and lossy encoding can still produce higher levels. Measure the encoded file separately when delivery levels matter.

## Under the hood

[NYM.jsfx](NYM.jsfx) contains the audio path and the interface. The audio thread stores aligned stereo input and output samples and short peak summaries in circular buffers. The display thread compares two Hann-windowed FFTs using 201 logarithmically spaced bands. It combines power from both channels and smooths each input/output pair with the same timing. The faceplate and halftone pattern are cached until the window changes size.

The minimum-phase path uses a one-pole split. The linear-phase option uses a symmetric triangular FIR. The oversampling filters process the nonlinear residual, which is added back to a delay-aligned dry path. The limiter uses 1.5 ms of lookahead.

Tested in REAPER 7.80 on macOS with Apple silicon. The audio checks covered 44.1, 48 and 96 kHz, including bypass alignment, mono output, stereo width, linked and independent limiting, and the sample ceiling under heavy drive.
