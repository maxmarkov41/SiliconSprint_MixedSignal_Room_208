# Round 2 — Question 6: Song Loop

## Challenge Overview
- **Points:** 300
- **Circuit Required:** Round 1 Q5 chain (Q4 SAR ADC and Q2 DAC)
- **Task:** Digitize [`song.wav`](song.wav) at 8000 conversions per second, reconstruct it as [`song_out.wav`](song_out.wav), and inspect the output spectrogram to reveal the message.

---

## Circuit Design & Technical Details
In [`Room_208_song_loop.asc`](Room_208_song_loop.asc), the input audio drives the 6-bit SAR ADC and reconstructed 6-bit bipolar DAC. The LTspice transient run covers 2 seconds and exports `V(out)` to `song_out.wav` at 48 kHz.

## Decoded Output
The output spectrogram reveals `WRAP4K`.

**Recovered Flag:** `BV{WRAP4K}` (stored in [`flag.txt`](flag.txt)).

### Output Spectrogram
![Song Loop output spectrogram](Room_208_song_loop.png)

---

## Files Included
- [`Room_208_song_loop.asc`](Room_208_song_loop.asc) — LTspice ADC/DAC schematic
- [`song.wav`](song.wav) — Challenge input audio
- [`song_out.wav`](song_out.wav) — Reconstructed output audio
- [`Room_208_song_loop.png`](Room_208_song_loop.png) — Output spectrogram screenshot
- [`flag.txt`](flag.txt) — Extracted flag
- [`README.txt`](README.txt) — Original challenge instructions
