# NYM — Not Your Max

A stereo loudness processor for REAPER. Shape the attack, add harmonics and widen the sides with three knobs. A lookahead limiter catches the output peaks.

**[Download NYM.jsfx](https://raw.githubusercontent.com/vdvukhzhilov/not-your-max/main/NYM.jsfx)** · [Source](NYM.jsfx) · [MIT license](LICENSE)

![NYM running in REAPER with the live waveform and gain reduction meters](docs/nym.png)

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

## Display and quality

Click the display to switch between **Waveform** and **Spectrum**. The waveform scrolls through roughly 9.6 seconds of stereo output. Teal tracks signal energy and pink shows the smoothed peak envelope. Hover to read the time or frequency at the cursor. The waveform uses a nonlinear scale. Spectrum uses a slower release to soften sudden changes. Spectrum uses a slower release to soften sudden changes. Read **IN** and **OUT** for sample peaks and **GR** for gain reduction.

Open **OS** and choose **1×**, **2×** or **4×**. Only the nonlinear part of the signal runs at the higher rate. The default is **2×**. The gear opens the phase, stereo link and dither controls. Stop playback before changing oversampling or phase, since both affect the latency reported to REAPER.

<details>
<summary>Oversampling menu</summary>

![The OS menu with 2x selected](docs/oversampling.png)

</details>

Leave dither off during mixing. If you use NYM for final 16-bit or 24-bit quantization, avoid adding dither again in the render settings.

**Out Max limits sample peaks.** Inter-sample peaks and lossy encoding can still produce higher levels. Measure the encoded file separately when delivery levels matter.

## Under the hood

[NYM.jsfx](NYM.jsfx) contains the audio path and the interface. The audio thread stores stereo samples and short peak and energy summaries in circular buffers. The display thread reads those buffers, computes the spectrum and caches the textured faceplate until the window changes size.

The minimum-phase path uses a one-pole split. The linear-phase option uses a symmetric triangular FIR. The oversampling filters process the nonlinear residual, which is added back to a delay-aligned dry path. The limiter uses 1.5 ms of lookahead.

Tested in REAPER 7.80 on macOS with Apple silicon. The audio checks covered 44.1, 48 and 96 kHz, including bypass alignment, mono output, stereo width, linked and independent limiting, and the sample ceiling under heavy drive.
