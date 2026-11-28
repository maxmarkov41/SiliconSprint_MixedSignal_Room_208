# Round 1 — Question 2: 6-bit Bipolar DAC

## Objective
Design a 6-bit bipolar DAC in LTspice using only **E24 resistors** and up to 3 `UniversalOpAmp2` op-amps powered by `VCC = +5 V` and `VEE = -5 V`, using `VREF = 3.2 V`.

- **Inputs:** `D5` (MSB) through `D0` (LSB), driven at `0 V` or `3.2 V`.
- **Target Output:** $\text{OUT} = (\text{code} - 32) \times 50\text{ mV}$ (`-1.60 V` for code `0`, `0.00 V` for code `32`, `+1.55 V` for code `63`) across `RLOAD = 10 kΩ`.

---

## Circuit Design & Technical Details

The circuit splits the 6 bits into two 3-bit weighted summing banks and combines them with a `VREF` bipolar offset in a third summing stage:

1. **Lower 3-bit Bank (`D0–D2` $\rightarrow$ `U1`):**
   - Each lower bit passes through a `3 kΩ / 1 kΩ` resistive divider (`R17/R16`, `R19/R18`, `R21/R20`) providing a $\div 4$ voltage scale before entering `U1`'s inverting summer (`R4+R5 = 40 kΩ` on `D0`, `R6 = 20 kΩ` on `D1`, `R7 = 10 kΩ` on `D2`; feedback `R12 || R13 = 5 kΩ`).
2. **Upper 3-bit Bank (`D3–D5` $\rightarrow$ `U2`):**
   - `D3` enters through `R8+R9 = 40 kΩ`, `D4` through `R10 = 20 kΩ`, and `D5` through `R11 = 10 kΩ`, with feedback `R14 || R15 = 5 kΩ`.
3. **Bipolar Offset & Output Summer (`U3`):**
   - `U3` (`R3 = 10 kΩ` feedback) sums:
     - `U2` output through `R2 = 10 kΩ` (gain `-1`)
     - `U1` output through `R1 = 20 kΩ` (gain `-0.5`, matching the `1/8` bank ratio together with the input divider)
     - `VREF = 3.2 V` through `R22 = 20 kΩ` (offset `-1.60 V`)
   - Result spans `-1.60 V` to `+1.55 V` with code `32` centered at `0 V`.

---

## Output & Verification

From [`Room_208_Q2.log`](Room_208_Q2.log):
- `c0` (code 0): `-1.60000 V`
- `c32` (code 32): `-7.72 µV` ($\approx 0.000\text{ V}$)
- `c63` (code 63): `+1.53150 V`

### Schematic
![Q2 Schematic](Assets/Room_208_Q2_schematic.png)

### Output Waveform (`V(out)`)
![Q2 Output Staircase](Room_208_Q2.png)

---

## Files Included
- [`Room_208_Q2.asc`](Room_208_Q2.asc) — LTspice schematic
- [`Room_208_Q2.png`](Room_208_Q2.png) — Output staircase screenshot
- [`Room_208_Q2.log`](Room_208_Q2.log), [`Room_208_Q2.net`](Room_208_Q2.net), [`Room_208_Q2.raw`](Room_208_Q2.raw), [`Room_208_Q2.op.raw`](Room_208_Q2.op.raw), [`Room_208_Q2.db`](Room_208_Q2.db) — Simulation output files
- [`Q2_problem_statement.pdf`](Q2_problem_statement.pdf), [`Q2_block_diagram.png`](Q2_block_diagram.png), [`Q2_target_output.png`](Q2_target_output.png) — Reference specifications
