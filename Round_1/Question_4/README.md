# Round 1 — Question 4: 6-bit SAR ADC

## Objective
Build the DAC + comparator judge block inside the provided 6-bit Successive Approximation Register (SAR) ADC test bench using only **E24 resistors** and up to 3 `UniversalOpAmp2` op-amps powered by `VCC = +5 V` and `VEE = -5 V`.

- **Inputs from SAR Brain:** Current 6-bit guess `G5` (MSB) through `G0` (LSB) (`0 V` or `3.2 V`), held input voltage `VH` (`-1.6 V` to `+1.55 V`), and `VREF = 3.2 V`.
- **Target Output:** `CMP` HIGH (`+5 V`) when $\text{VH} > (\text{guess} - 32) \times 50\text{ mV}$, and LOW (`-5 V`) otherwise.

---

## Circuit Design & Technical Details

The judge circuit in [`Room_208_Q4.asc`](Room_208_Q4.asc) uses 3 `UniversalOpAmp2` op-amps (`U1`, `U2`, `U3`) and standard E24 resistors:

1. **Guess DAC Summing Stage (`U1`):**
   - Binary-weighted inverting summer with `10 kΩ` feedback (`R2`) and E24 resistor networks on `G0–G5`:
     - `G0`: `R1 + R3` (`300 kΩ + 20 kΩ = 320 kΩ`)
     - `G1`: `R4 + R5 + R6` (`75 kΩ + 75 kΩ + 10 kΩ = 160 kΩ`)
     - `G2`: `R7` + `R8 || R9` (`75 kΩ + (10 kΩ || 10 kΩ) = 80 kΩ`)
     - `G3`: `R10 + R11` (`20 kΩ + 20 kΩ = 40 kΩ`)
     - `G4`: `R12` (`20 kΩ`)
     - `G5`: `R13` (`10 kΩ`)
2. **Bipolar Level-Shifting / Inversion Stage (`U2`):**
   - Uses `R14–R17` (`10 kΩ` E24 resistors) with `VREF` to invert and shift the guess DAC voltage into the bipolar range `-1.60 V` to `+1.55 V`.
3. **Comparator (`U3`):**
   - Open-loop `UniversalOpAmp2` comparing the held input `VH` against the reconstructed guess voltage to drive `CMP`.

---

## Output & Verification

The comparator output switches between approximately `-5 V` and `+5 V` as the held input crosses the SAR guess voltage.

### Comparator Output (`V(cmp)`)
![Q4 Comparator Output](Room_208_Q4.png)

### Schematic & Reference Diagrams

### Schematic
![Q4 Schematic](Assets/Room_208_Q4_schematic.png)

| Block Diagram | Target Output |
| :---: | :---: |
| ![Q4 Block Diagram](Q4_block_diagram.png) | ![Q4 Target Output](Q4_target_output.png) |

---

## Files Included
- [`Room_208_Q4.asc`](Room_208_Q4.asc) — LTspice schematic with SAR brain test bench and judge circuit
- [`Room_208_Q4.png`](Room_208_Q4.png) — Comparator output waveform
- [`Assets/Room_208_Q4_schematic.png`](Assets/Room_208_Q4_schematic.png) — LTspice schematic screenshot
- [`Q4_problem_statement.pdf`](Q4_problem_statement.pdf), [`Q4_block_diagram.png`](Q4_block_diagram.png), [`Q4_target_output.png`](Q4_target_output.png) — Reference specifications

