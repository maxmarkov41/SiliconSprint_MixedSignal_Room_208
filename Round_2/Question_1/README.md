# Round 2 — Question 1: Look Closer

## Challenge Overview
- **Points:** 50
- **Tools Required:** Audacity / Spectrogram viewer
- **Task:** Recover the flag hidden inside the noise/hiss audio file [`hiss.wav`](hiss.wav).

---

## Approach & Technical Details
1. Opened [`hiss.wav`](hiss.wav) (`44100 Hz`, 16-bit PCM mono, 8 seconds) in spectrogram view (`Hann` window, `2048`-sample FFT).
2. Inspecting the `2 kHz – 6 kHz` frequency band over `0:00 – 0:08` reveals the flag rendered directly into the frequency spectrum.

**Recovered Flag:** `BV{SP3CTRUM}`

---

## Output Screenshot
![Look Closer Spectrogram](<Assets/Screenshot 2026-11-28 at 01.34.32.png>)

---

## Files Included
- [`hiss.wav`](hiss.wav) — Challenge input audio
- [`README.txt`](README.txt) — Original challenge instructions
- [`Assets/Screenshot 2026-11-28 at 01.34.32.png`](<Assets/Screenshot 2026-11-28 at 01.34.32.png>) — Spectrogram revealing the flag
