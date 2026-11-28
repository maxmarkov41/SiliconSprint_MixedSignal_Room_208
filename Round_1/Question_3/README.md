# Round 1 — Question 3: 3-bit Flash ADC

## Objective
Design a 3-bit Flash (Parallel) ADC in LTspice using only **E24 resistors** and up to 7 `UniversalOpAmp2` op-amps powered by `VCC = +5 V` and `VEE = -5 V`.

- **Input:** `VIN` ramping linearly from `0 V` to `3.2 V` over `32 ms`.
- **Reference:** `VREF = 3.2 V`.
- **Target Outputs:** Seven thermometer-coded outputs `T1–T7` where `Tk` transitions from LOW (`-5 V`) to HIGH (`+5 V`) when $\text{VIN} > k \times 0.4\text{ V}$ (`0.4 V, 0.8 V, 1.2 V, 1.6 V, 2.0 V, 2.4 V, 2.8 V`).

---

## Circuit Design & Technical Details

1. **Precision Resistor Divider Ladder:**
   - Eight equal `10 kΩ` E24 resistors (`R1–R8`) connected in series from `VREF = 3.2 V` to ground (`0 V`).
   - Each resistor drops $\frac{3.2\text{ V}}{8} = 0.4\text{ V}$, generating exact tap voltages at `2.8 V`, `2.4 V`, `2.0 V`, `1.6 V`, `1.2 V`, `0.8 V`, and `0.4 V`.

2. **Open-Loop Comparator Bank (`U1–U7`):**
   - Seven `UniversalOpAmp2` comparators with no negative feedback.
   - `VIN` is routed to each non-inverting (`+`) input, and the corresponding resistor-ladder tap is routed to the inverting (`-`) input.
   - Output `Tk` swings sharply from `-5 V` to `+5 V` as `VIN` crosses its threshold.

---

## Output & Verification

### Schematic
![Q3 Schematic](Assets/Room_208_Q3_schematic.png)

### Output Waveforms (`V(t1)` – `V(t7)` vs `V(vin)`)
![Q3 Comparator Waveforms](Room_208_Q3.png)

---

## Files Included
- [`Room_208_Q3.asc`](Room_208_Q3.asc) — LTspice schematic
- [`Room_208_Q3.png`](Room_208_Q3.png) — Output waveform screenshot
- [`Room_208_Q3.plt`](Room_208_Q3.plt) — LTspice waveform plot configuration
- [`Q3_problem_statement.pdf`](Q3_problem_statement.pdf), [`Q3_block_diagram.png`](Q3_block_diagram.png), [`Q3_target_output.png`](Q3_target_output.png) — Reference specifications
