# Round 2 — Question 5: Bipolar Beacon

## Challenge Overview
- **Points:** 200
- **Circuit Required:** Round 1 Q2 6-bit Bipolar DAC
- **Task:** Reconstruct the 6-bit PWL stream (`b0.txt–b5.txt` at 8000 codes/s over 4.8 s) through the 6-bit bipolar DAC to produce [`beacon_out.wav`](beacon_out.wav) and decode the beacon's message.

---

## Circuit Design & Technical Details
In [`Room_208_beacon.asc`](Room_208_beacon.asc):
- Uses the 3-op-amp (`U1`, `U2`, `U3`) 6-bit bipolar DAC from Round 1 Question 2:
  - Lower 3 bits (`D0–D2`) scaled via `3 kΩ / 1 kΩ` dividers into `U1` (`40 kΩ / 20 kΩ / 10 kΩ`, feedback `5 kΩ`).
  - Upper 3 bits (`D3–D5`) summed by `U2` (`40 kΩ / 20 kΩ / 10 kΩ`, feedback `5 kΩ`).
  - Output summer `U3` (`10 kΩ` feedback) combines `U2` (`10 kΩ`), `U1` (`20 kΩ`), and `VREF = 3.2 V` (`R22 = 20 kΩ`) to generate bipolar `OUT` driving `RLOAD1 = 10 kΩ`.
- LTspice directive `.wave beacon_out.wav 16 48000 V(out)` exports the reconstructed audio signal.

---

## Decoded Output

Inspecting / listening to [`beacon_out.wav`](beacon_out.wav) reveals Morse code:
- **Morse:** `- ... / .---- / -..- / ---.. / .. / -`
- **Decoded Text:** `S1XBIT`

**Recovered Flag:** `BV{S1XBIT}` (stored in [`flag.txt`](flag.txt)).

---

## Files Included
- [`Room_208_beacon.asc`](Room_208_beacon.asc) — LTspice schematic with 6-bit bipolar DAC
- [`beacon_out.wav`](beacon_out.wav) — Generated audio output from LTspice
- [`b0.txt`](b0.txt)–[`b5.txt`](b5.txt) — Challenge PWL bit-stream inputs
- [`flag.txt`](flag.txt) — Extracted flag
- [`README.txt`](README.txt) — Original challenge instructions
