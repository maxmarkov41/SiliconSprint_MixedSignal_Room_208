# Round 1 — Question 5: Song Loop (Sound → ADC → DAC → Sound)

## Objective
Connect the 6-bit SAR ADC (Question 4) and 6-bit Bipolar DAC (Question 2) in LTspice to digitize an audio input (`practice.wav` on node `SIG`, `0.75 s` at `8000` conversions/s) into 6-bit codes `B0–B5` and reconstruct the analog output `OUT` (exported via `.wave Room_208_Q5_out.wav 16 48000 V(out)`).

- **Allowed parts:** Standard **E24 resistors**, capacitors, and up to 6 `UniversalOpAmp2` op-amps powered by `VCC = +5 V` and `VEE = -5 V`.
- **Output constraint:** `OUT` drives `RLOAD1 = 10 kΩ` and must stay within `±1 V` to prevent clipping in the output `.wav` file.

---

## Circuit Design & Technical Details

In [`Room_208_Q5.asc`](Room_208_Q5.asc), 6 `UniversalOpAmp2` op-amps are used across the two boxes:

1. **Input Path (`SIG` $\rightarrow$ `VIN`):**
   - Keeps `RIN = 1 Ω` connecting `VSIG` (`wavefile=practice.wav chan=0`) directly to the SAR sample-and-hold input `VIN`.
2. **Box 1 — 6-bit SAR ADC Judge (`U4`, `U5`, `U6`):**
   - Binary-weighted guess DAC (`R23–R34` on `G0–G5`, feedback `R35 = 10 kΩ` on `U4`), intermediate stage (`U5`, `R36 = R37 = 10 kΩ`), and open-loop comparator (`U6`) comparing `VH` against the guess voltage to drive `CMP`.
3. **Box 2 — 6-bit Bipolar Reconstruction DAC (`U1`, `U2`, `U3`):**
   - Lower 3-bit bank (`B0–B2`) attenuated via `3 kΩ / 1 kΩ` dividers (`R16–R21`) into `U1` (`R4+R5 = 40 kΩ`, `R6 = 20 kΩ`, `R7 = 10 kΩ`, feedback `R12 || R13 = 5 kΩ`).
   - Upper 3-bit bank (`B3–B5`) summed by `U2` (`R8+R9 = 40 kΩ`, `R10 = 20 kΩ`, `R11 = 10 kΩ`, feedback `R14 || R15 = 5 kΩ`).
   - Output summing amplifier `U3` combines `U1` (`R1 = 20 kΩ`) and `U2` (`R2 = 10 kΩ`) with feedback `R3 = 100 kΩ` into `RLOAD1 = 10 kΩ`.

---

## Output & Verification

- Transient simulation completed over `0.75 s` (`62.264 s` elapsed in [`Room_208_Q5.log`](Room_208_Q5.log)), producing [`Room_208_Q5_out.wav`](Room_208_Q5_out.wav).

### Output Waveform (`V(out)`)
![Q5 Output Waveform](Room_208_Q5.png)

### Schematic
![Q5 Schematic](Assets/Room_208_Q5_schematic.png)

### Reference Diagrams

| Block Diagram | Target Output |
| :---: | :---: |
| ![Q5 Block Diagram](Q5_block_diagram.png) | ![Q5 Target Output](Q5_target_output.png) |

---

## Files Included
- [`Room_208_Q5.asc`](Room_208_Q5.asc) — LTspice schematic
- [`Room_208_Q5.png`](Room_208_Q5.png) — Output waveform screenshot
- [`Assets/Room_208_Q5_schematic.png`](Assets/Room_208_Q5_schematic.png) — LTspice schematic screenshot
- [`Room_208_Q5_out.wav`](Room_208_Q5_out.wav) — Reconstructed output audio
- [`practice.wav`](practice.wav) — Input test audio required by `VSIG`
- [`Room_208_Q5.log`](Room_208_Q5.log), [`Room_208_Q5.net`](Room_208_Q5.net), [`Room_208_Q5.op.raw`](Room_208_Q5.op.raw), [`Room_208_Q5.plt`](Room_208_Q5.plt) — Simulation output & plot configuration files
- [`Q5_problem_statement.pdf`](Q5_problem_statement.pdf), [`Q5_block_diagram.png`](Q5_block_diagram.png), [`Q5_target_output.png`](Q5_target_output.png) — Reference specifications

