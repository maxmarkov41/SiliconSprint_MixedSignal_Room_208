# Round 2 — Question 3: Hex Painter

## Challenge Overview
- **Points:** 150
- **Circuit Required:** Two copies of the Round 1 Q1 4-bit DAC
- **Task:** Drive X and Y deflection DACs from `x_d0..x_d3.txt` and `y_d0..y_d3.txt`, then plot `V(outy)` against `V(outx)` in LTspice to reveal two words.

---

## Circuit Design & Technical Details
In [`Room_208_hex_painter.asc`](Room_208_hex_painter.asc):
- **X-axis DAC (`U1`, `U2`):** Driven by PWL inputs `x_d0.txt`–`x_d3.txt` using the Round 1 Q1 weighted-summing DAC (`10 kΩ`, `20 kΩ`, `39 kΩ + 1 kΩ`, `75 kΩ + (10 kΩ || 10 kΩ)`) and unity-gain inverter into `RLOADx = 10 kΩ`, generating `OUTX`.
- **Y-axis DAC (`U3`, `U4`):** Independent second copy with distinct internal node/component names, driven by `y_d0.txt`–`y_d3.txt` into `RLOADy = 10 kΩ`, generating `OUTY`.
- Plotting `V(outy)` with `V(outx)` on the horizontal axis traces two words: **`NEAT`** (top) and **`WAVE`** (bottom).

**Recovered Flag:** `BV{NEAT_WAVE}`

---

## Output Screenshot (`V(outy)` vs `V(outx)`)
![Hex Painter XY Output](<Assets/Screenshot 2026-11-28 at 02.46.20.png>)

---

## Files Included
- [`Room_208_hex_painter.asc`](Room_208_hex_painter.asc) — LTspice schematic with dual 4-bit DACs
- [`x.hex`](x.hex), [`y.hex`](y.hex), [`x_d0.txt`](x_d0.txt)–[`x_d3.txt`](x_d3.txt), [`y_d0.txt`](y_d0.txt)–[`y_d3.txt`](y_d3.txt) — Challenge PWL bit-stream inputs
- [`README.txt`](README.txt) — Original challenge instructions
- [`Assets/Screenshot 2026-11-28 at 02.46.20.png`](<Assets/Screenshot 2026-11-28 at 02.46.20.png>) — XY plot output
