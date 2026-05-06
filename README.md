# ⚡ FOURIER DJ PRO v4

A browser-based, zero-dependency DJ application built on the **Web Audio API**, demonstrating Fourier Series and Fourier Transform concepts through real, playable audio tools. Open the HTML file in any modern browser — no installation, no server required.

---

## What It Is

Fourier DJ Pro is a fully functional two-deck DJ mixer where every knob, filter, and spectrum visualisation is a direct implementation of Fourier analysis. It is simultaneously a usable music tool and an interactive lesson in DSP. The synthesised demo tracks are literal Fourier Series: sums of weighted sinusoids. The spectrum analyser plots the FFT magnitude |X[k]| in real time. The EQ and filter controls reshape the Fourier coefficients of the signal before it reaches your speakers.

---

## Features

### Dual Deck Mixer
- Load any audio file (MP3, WAV, OGG, FLAC, etc.) by clicking **LOAD** or dragging and dropping a file onto a deck panel.
- Interactive **turntable wheel** — drag to scratch in real time, controlling `playbackRate` directly. Release to brake with simulated motor inertia.
- Keyboard scratch support (arrow keys for Deck 1, H/J for Deck 2).
- **VU meters** showing live RMS amplitude per deck.
- Animated beat indicator pulse during playback.
- Seek by clicking or dragging the mini waveform or the position slider.
- **Loop** toggle — loops the entire track.
- **CUE** button — returns playhead to the start.

### Hot Cues (4 per deck)
- **Left-click** an empty cue button to set it at the current playhead position.
- **Left-click** a set cue to jump to it instantly (seamless if playing).
- **Right-click** to set/overwrite a cue at the current position.
- **Middle-click** or `Ctrl+click` to delete a cue.
- Keyboard: keys `1–4` for Deck 1 cues, `7–0` for Deck 2 cues.

### Loop In / Out Points
- Set a precise loop region with **IN** and **OUT** markers.
- **LOOP** button activates the region using the Web Audio API's native `loopStart`/`loopEnd` on `AudioBufferSourceNode` — sample-accurate.
- **CLR** clears both markers and disables looping.

### BPM Detection & Sync Engine
- **AUTO BPM** analyses the waveform using an onset-flux autocorrelation algorithm on the low-frequency (kick/bass) content.
- Detected BPM is shown per deck and logged in the Sync tab's detection log.
- **SYNC D2→D1** adjusts Deck 2's `playbackRate` so its effective BPM matches Deck 1, then aligns playback phase.
- **SYNC D1→D2** does the reverse.
- **SYNC BOTH** calculates the average BPM of both decks and adjusts each to meet in the middle.
- **MASTER SYNC LOCK** continuously monitors Deck 1 and adjusts Deck 2 every 500 ms to remain locked.
- **Key Lock** (pitch lock) flags a deck so you are aware tempo changes will also shift pitch (Web Audio API does not natively separate pitch from tempo).
- **TAP TEMPO** — tap the `T` key or button repeatedly to measure BPM manually.
- **Pitch nudge** buttons: ±1% and ±5% per deck, plus a reset.
- Phase alignment bar shows beat phase synchronisation between the two decks, turning amber when they drift.

### EQ Tab — Parametric Equaliser
- 7 vertical band sliders per deck covering: Sub Bass (20–60 Hz), Bass (60–250 Hz), Lo Mid (250–500 Hz), Mid (500–2 kHz), Hi Mid (2–4 kHz), Treble (4–8 kHz), Air (8–20 kHz).
- Three global band controls — Bass Boost (low shelf at 200 Hz), Mid (peaking filter at 1 kHz, Q=1), Treble (high shelf at 4 kHz) — each adjustable from −15 dB to +15 dB.
- Volume and Pitch sliders per deck also live here.
- All adjustments are applied in real time with a 20 ms exponential ramp (`setTargetAtTime`) to avoid clicks.

### Filters Tab — Frequency Filter Controls
- **Low-Pass Filter** (200 Hz – 20 kHz): removes Fourier components above the cutoff.
- **High-Pass Filter** (20 Hz – 8 kHz): removes Fourier components below the cutoff.
- **Notch Filter** (0 – 20 kHz): eliminates a narrow band of frequencies. The Q is computed as `f_centre / bandwidth`.
- **Resonance (Q)** (0.001 – 20): controls the sharpness of both the LP and HP cutoffs, adding a resonant peak at the cutoff edge above Q=1.
- **Live filter response diagram** — a canvas that queries all active `BiquadFilterNode` objects at 512 logarithmically spaced frequencies (20 Hz – 20 kHz) and plots the combined H(f) curve in dB, updated in real time as you move any slider.
- **Presets** per deck:

| Preset | Effect |
|---|---|
| 🎵 FLAT | Reset all filters and EQ to neutral |
| 🥁 BEATS | Band-pass 20–280 Hz, silences mid and treble stems |
| 🎸 BASS+ | Low shelf +10 dB, mid −3 dB, treble −8 dB |
| 🎹 TREBLE+ | Low shelf −8 dB, high shelf +10 dB |
| 📻 PHONE | Band-pass 300–3400 Hz, telephone simulation |
| 📼 LO-FI | Low-pass at 5 kHz with resonance, reduced treble |
| 🏟 STADIUM | Bass +7, mid −5, treble +6 with low resonance |
| 🎤 VOCAL | Band-pass 300–4000 Hz, kills bass and treble stems |
| 🌊 SWEEP↓ | Low-pass at 800 Hz with high resonance |
| 🔥 SWEEP↑ | High-pass at 800 Hz with high resonance |

### Stem Isolation
- Three parallel frequency paths per deck — Bass (20–250 Hz), Mid/Vocal (250–4000 Hz), Treble (4–20 kHz) — each with its own `BiquadFilter` pair and `GainNode`.
- **BEAT ISO** button silences the mid and treble stems and tightens the HP/LP around the kick band (20–300 Hz).
- Stems can be controlled individually from the EQ tab or via presets.

### Spectrum Tab — Real-Time FFT Analyser
- Dual spectrum canvases, one per deck, updated every 3 animation frames (~50 ms).
- Plots `|X[k]|` — the magnitude of each DFT frequency bin from the `AnalyserNode` (FFT size 2048, Hanning window, 0.75 smoothing constant).
- X-axis is logarithmic (20 Hz – 20 kHz) with decade labels.
- Colour-coded band overlays: Bass (pink), Mid (gold), Treble (cyan).
- Bar colour shifts from cyan → gold → pink as amplitude approaches clipping.

### Waveform Tab — Time Domain Display
- Full-length waveform canvas per deck showing x(t) — the time-domain amplitude envelope computed as a peak-hold downsample to 2000 points.
- A moving playhead line shows current position.
- Refresh button forces a redraw.

### Sync Tab — Dedicated Beat Matching Panel
- Large BPM readout per deck (40px Orbitron font).
- Pitch/tempo slider (50%–200%) with fine nudge buttons.
- Phase alignment bar updating every 200 ms.
- BPM detection log with timestamped results.

### Theory Tab — Fourier Reference
Built-in reference covering:
1. **Fourier Series** — formula, coefficients, musical meaning of harmonics and timbre.
2. **DFT & FFT** — the DFT formula, Cooley-Tukey O(N log N) complexity, bin-to-frequency mapping.
3. **Filter Pipeline** — `x[n] → FFT → X[k]·H[k] → IFFT → y[n]` with mask definitions for LP, HP, notch, bass boost, beat isolate.
4. **Hanning Window** — formula and why it prevents spectral leakage.
5. **Nyquist-Shannon Theorem** — `f_sample ≥ 2·f_max` and browser sample rates.
6. **Full audio pipeline diagram** — every node from `AudioBufferSourceNode` to `AudioContext.destination`.

### Demo Track Generator
Clicking **GEN DEMO D1** or **GEN DEMO D2** synthesises a 16-second Fourier Series tone directly in JavaScript:

```
audio(t) = 0.7·sin(2π·60t) + 0.45·sin(2π·110t) + 0.38·sin(2π·220t)
         + 0.22·sin(2π·330t) + 0.55·sin(2π·440t) + 0.14·sin(2π·880t)
         + 0.08·sin(2π·1320t) + 0.05·sin(2π·1760t)
         + kick envelope at 55 Hz (repeating every 0.5 s)
```

BPM analysis runs automatically after generation.

### Export
- **EXPORT FILTERED WAV** — renders the track offline through the current HP/LP/EQ filter settings using `OfflineAudioContext` and downloads a 16-bit PCM WAV file. Processing is done entirely in the browser.

### Track Queue
- Preload multiple files via the centre panel.
- Select any queued track and load it to either deck without interrupting the other.

---

## Audio Signal Chain

```
AudioBufferSourceNode (file or synth)
  └─ GainNode (per-deck volume)
       └─ BiquadFilter: highpass
            └─ BiquadFilter: lowpass
                 └─ BiquadFilter: notch
                      └─ BiquadFilter: bass lowshelf (EQ)
                           └─ BiquadFilter: mid peaking (EQ)
                                └─ BiquadFilter: treble highshelf (EQ)
                                     ├─ [Bass stem: HP→LP→Gain]  ─┐
                                     ├─ [Mid stem:  HP→LP→Gain]  ─┤─→ StemMerge GainNode
                                     └─ [Treble stem: HP→LP→Gain]─┘
                                                                    └─ AnalyserNode (FFT)
                                                                         └─ GainNode (crossfade)
                                                                              └─ GainNode (master)
                                                                                   └─ AudioContext.destination
```

The crossfader uses a **constant-power law**: `gain1 = cos(x·π/2)`, `gain2 = cos((1−x)·π/2)`, preserving perceived loudness at all positions.

---

## Keyboard Shortcuts

Press `?` in the app to open the interactive shortcut overlay.

### Deck 1
| Key | Action |
|---|---|
| `Space` | Play / Pause Deck 1 |
| `Q` | Cue (return to start) |
| `A` | Toggle loop |
| `Z` | Toggle beat isolation |
| `S` | Set loop IN point |
| `D` | Set loop OUT point |
| `F` | Clear loop |
| `R` | Reset pitch to 100% |
| `1–4` | Trigger hot cues C1–C4 |
| `←` / `→` | Scratch backward / forward |
| `↑` / `↓` | Nudge pitch ±2% (hold Shift for ±10%) |
| `B` | Auto-detect BPM |

### Deck 2
| Key | Action |
|---|---|
| `Enter` | Play / Pause Deck 2 |
| `P` | Cue |
| `L` | Toggle loop |
| `;` | Toggle beat isolation |
| `K` | Set loop IN |
| `I` | Set loop OUT |
| `O` | Clear loop |
| `V` | Reset pitch |
| `7–0` | Trigger hot cues C1–C4 |
| `H` / `J` | Scratch forward / backward |
| `E` / `X` | Nudge pitch ±2% |
| `N` | Auto-detect BPM |

### Global
| Key | Action |
|---|---|
| `T` | Tap tempo |
| `Y` | Sync Deck 2 → Deck 1 |
| `U` | Sync Deck 1 → Deck 2 |
| `G` | Sync both decks |
| `M` | Toggle Master Sync Lock |
| `,` / `.` | Nudge crossfader left / right |
| `Shift+Space` | Play both decks |
| `F1–F7` | Switch tabs (Mixer / EQ / Filters / Spectrum / Waveform / Sync / Theory) |
| `?` | Open / close keyboard shortcut overlay |
| `Esc` | Close overlay |

---

## How to Run

1. Download `fourier_dj_pro_v4.html`.
2. Open it in any Chromium-based or Firefox browser (Chrome, Edge, Brave, Firefox 76+).
3. Click anywhere on the page to activate the `AudioContext` (browser security requirement).
4. Click **GEN DEMO D1** and **GEN DEMO D2** to generate built-in Fourier Series tones immediately, or load your own audio files.

No build step, no npm, no server. Everything runs in a single self-contained HTML file.

---

## Browser Compatibility

| Browser | Support |
|---|---|
| Chrome / Edge 88+ | ✅ Full |
| Firefox 76+ | ✅ Full |
| Safari 14.1+ | ✅ Full |
| Mobile Chrome / Safari | ✅ Touch scratch supported |

The app uses: `AudioContext`, `BiquadFilterNode`, `AnalyserNode`, `OfflineAudioContext`, `AudioBufferSourceNode`, Canvas 2D API, `requestAnimationFrame`, `FileReader`, `DataView`.

---

## Technical Notes

- **FFT size**: 2048 bins. At 44100 Hz sample rate, each bin represents approximately 21.5 Hz. Smoothing constant 0.75.
- **BPM detection**: onset-flux autocorrelation on the low-frequency (bass/kick) channel. Searches the range 60–200 BPM.
- **Scratch**: turntable drag angle difference is converted to a `playbackRate` multiplier. On release, an exponential brake ramps the rate back to the deck's set pitch over ~30 frames.
- **Crossfader law**: constant-power cosine curve — no loudness dip at centre.
- **Filter response diagram**: queries each `BiquadFilterNode` via `getFrequencyResponse()` at 512 log-spaced test frequencies, multiplies all magnitudes together, and plots the result in dB.
- **Export**: uses `OfflineAudioContext` to render the full track through the filter chain off the main thread, then encodes the result as a 16-bit PCM WAV using `DataView` and triggers a download.

---

## License

Single-file HTML application. No third-party libraries or assets. Free to use, modify, and distribute.
