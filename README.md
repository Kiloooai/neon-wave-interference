# Neon Wave Interference

**Interactive wave superposition simulator — multiple point sources emit radial sine waves that interfere, creating mesmerizing moiré patterns and nodal lines in glowing neon.**

![Neon Wave Interference Screenshot](screenshot.png)

---

## What is this?

Neon Wave Interference visualizes the principle of wave superposition. Several point sources emit continuous radial waves. Where peaks meet, they constructively interfere (brighter); where a peak meets a trough, they destructively interfere (darker). The resulting pattern of bright and dark bands — the interference fringes — evolves in real time as the sources' phases drift.

It's a digital version of the classic double-slit experiment, but with arbitrarily many sources and full control over wave properties.

---

## Features

- **Multiple wave sources** – Up to 8 independent emitters, each with slight frequency/amplitude variations
- **Real-time interference** – Full wave superposition computed each frame
- **Neon glow rendering** – Smooth scaling + bright HSL colors create a soft neon look
- **Fully adjustable** – Source count, wave speed, base frequency, amplitude, damping, color cycle
- **Interactive** – Click anywhere to add a new source; the pattern instantly reacts
- **Pause / Clear / Randomize** – Full control
- **Low-res grid scaled up** – Efficient computation with retro pixel-aesthetic smooth scaling
- **Single HTML file** – Zero dependencies

---

## Technical Details

- Grid-based simulation: each cell computes sum of `amp * sin(dist * freq + phase)` from all sources
- Grid scale factor 6 (e.g. 1920×1080 → 320×180 computational grid) for performance
- Wave phase advances each frame based on wave speed and frequency
- Amplitude normalized to source count; mapped to HSL lightness and alpha
- Positive amplitudes use base hue; negative amplitudes use base hue + 180° (complement) for contrast
- `requestAnimationFrame` loop runs at 60fps

---

## The Physics

 Waves obey the **superposition principle**: when two or more waves meet, the resulting displacement is the algebraic sum of their individual displacements.

- **Constructive interference**: peaks align → brighter/higher amplitude
- **Destructive interference**: peak meets trough → darker/lower amplitude
- **Nodal lines**: locations of persistent destructive interference (dark bands)

In this simulation, each source emits a circular wave: `A · sin(k·r − ω·t + φ)`. The total amplitude at any point is the sum over all sources. The visual encoding maps amplitude to brightness and hue.

---

## Controls

| Parameter | Effect |
|-----------|--------|
| **Sources** | Number of wave emitters (1–8). Click to add more. |
| **Wave Speed** | How fast the phases advance (and thus the pattern evolves) |
| **Base Freq** | Base spatial frequency (wavelength) of the waves |
| **Amplitude** | Strength of each wave (brightness) |
| **Damping** | Not used in continuous waves (kept for potential future) |
| **Color Cycle** | Speed of global hue rotation through the rainbow |

---

## How to Use

1. Open `index.html` in any modern browser
2. Watch interference patterns emerge from the sources
3. Click anywhere to plant an additional source and see the pattern warp
4. Drag sliders to tweak wave properties in real time
5. Hit **Randomize** for a surprise configuration
6. **Pause** to freeze the current pattern, **Clear** to remove all sources

---

## Example Configurations

- **Classic Double-Slit** – Sources: 2, close together, same frequency → parallel fringes
- **Triplet Moiré** – Sources: 3 in a triangle → complex radial interference
- **Rapid Dance** – Wave Speed: 2.0, Color Cycle: 2.0 → frenetic color-shifting chaos
- **Slow Meditate** – Wave Speed: 0.2, Color Cycle: 0.1 → slowly evolving patterns
- **Fine Fringes** – Base Freq: 0.08 → tightly spaced interference lines
- **Coarse Blobs** – Base Freq: 0.005 → broad, gentle gradients

---

## The Real Story

There's something hypnotic about watching two waves meet and either amplify or cancel each other. It's the simplest demonstration of a fundamental principle that explains everything from noise-canceling headphones to the colors in soap bubbles. I wanted to play with that magic at scale — not just two sources, but a handful, each slightly different, so the pattern never quite repeats. The neon glow just makes it look like a 1980s physics lab gone beautifully wrong.

---

## License

Public domain — do whatever you want with it.

---

Built 2026-05-04 12:30 UTC — pushed to https://github.com/Kiloooai/neon-wave-interference
