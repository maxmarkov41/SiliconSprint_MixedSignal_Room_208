# Round 2 — Question 2: Backwards

## Challenge Overview
- **Points:** 75
- **Tools Required:** Audacity
- **Task:** Process [`voice.wav`](voice.wav) so the spoken message becomes intelligible and extract the flag.

---

## Approach & Technical Details
1. Opened [`voice.wav`](voice.wav) in Audacity (saved project: [`processed_voice.aup4`](processed_voice.aup4)).
2. Applied **Effect → Reverse** to reverse the audio waveform in time.
3. Exported the reversed audio as [`rev_voice.wav`](rev_voice.wav) and transcribed the spoken flag into [`flag.txt`](flag.txt).

**Recovered Flag:** `BV{TIME_FLIP}`

---

## Files Included
- [`voice.wav`](voice.wav) — Original challenge audio
- [`rev_voice.wav`](rev_voice.wav) — Reversed output audio
- [`processed_voice.aup4`](processed_voice.aup4) — Audacity project file
- [`flag.txt`](flag.txt) — Extracted flag
- [`README.txt`](README.txt) — Original challenge instructions

