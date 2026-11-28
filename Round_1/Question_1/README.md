# Round 1 — Question 1: 4-bit DAC

## Objective
Design a 4-bit Digital-to-Analog Converter (DAC) in LTspice using only standard **E24 resistors** (series/parallel combinations permitted) and up to 2 `UniversalOpAmp2` op-amps powered by `VCC = +5 V` and `VEE = -5 V`.

- **Inputs:** `D3` (MSB) through `D0` (LSB), driven at `0 V` or `3.2 V`.
- **Target Output:** $\text{OUT} = \text{code} \times 0.2\text{ V}$ (`0.0 V` for code `0` to `3.0 V` for code `15`) across a `10 kΩ` load (`RLOAD`).

---

## Circuit Design & Technical Details

The circuit uses a two-stage op-amp architecture:

1. **Stage 1 — Binary-Weighted Inverting Summer (`U1`):**
   - **Feedback network:** `R6 || R7 = 10 kΩ || 10 kΩ = 5 kΩ`
   - **Input weights (E24 combinations):**
     - `D3` (MSB): `R4 = 10 kΩ` (gain $= -0.5 \Rightarrow -1.6\text{ V}$)
     - `D2`: `R3 = 20 kΩ` (gain $= -0.25 \Rightarrow -0.8\text{ V}$)
     - `D1`: `R1 + R2 = 39 kΩ + 1 kΩ = 40 kΩ` (gain $= -0.125 \Rightarrow -0.4\text{ V}$)
     - `D0` (LSB): `R9 + (R10 || R11) = 75 kΩ + (10 kΩ || 10 kΩ) = 80 kΩ` (gain $= -0.0625 \Rightarrow -0.2\text{ V}$)
   - Output of `U1` is $-\text{code} \times 0.2\text{ V}$.

2. **Stage 2 — Unity-Gain Inverting Buffer (`U2`):**
   - `R8 = 10 kΩ` input resistor and `R5 = 10 kΩ` feedback resistor invert `U1`'s output to produce the positive staircase $\text{OUT} = +\text{code} \times 0.2\text{ V}$ while isolating the DAC from the `10 kΩ` load.

---

## Output & Verification

From [`Room_208_Q1.log`](Room_208_Q1.log), all 16 codes match the target values (`0.0000 V` at code 0 to `2.99999 V` at code 15):

- `c0`: `0 V` · `c1`: `0.20000 V` · `c4`: `0.80000 V` · `c8`: `1.59999 V` · `c12`: `2.39999 V` · `c15`: `2.99999 V`

### Schematic
![Q1 Schematic](Assets/Room_208_Q1_schematic.png)

### Output Waveform (`V(out)`)
![Q1 Output Staircase](Room_208_Q1.png)

---

## Files Included
- [`Room_208_Q1.asc`](Room_208_Q1.asc) — LTspice schematic
- [`Room_208_Q1.png`](Room_208_Q1.png) — Output staircase screenshot
- [`Room_208_Q1.log`](Room_208_Q1.log), [`Room_208_Q1.raw`](Room_208_Q1.raw), [`Room_208_Q1.op.raw`](Room_208_Q1.op.raw), [`Room_208_Q1.db`](Room_208_Q1.db) — Simulation output files
- [`Q1_problem_statement.pdf`](Q1_problem_statement.pdf), [`Q1_block_diagram.png`](Q1_block_diagram.png), [`Q1_target_output.png`](Q1_target_output.png) — Reference specifications
