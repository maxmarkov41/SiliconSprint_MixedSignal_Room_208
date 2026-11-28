# Round 2 — Question 4: Octal Meter

## Challenge Overview
- **Points:** 150
- **Circuit Required:** Round 1 Q3 3-bit Flash ADC (main circuit)
- **Task:** Feed the PWL voltage stream [`meter.txt`](meter.txt) (1 voltage step per millisecond) into the 3-bit Flash ADC, sample the octal digits (`0–7`) every millisecond (`k00–k41`), and decode the octal ASCII sequence into the flag.

---

## Circuit Design & Technical Details
In [`Room_208_octal_meter.asc`](Room_208_octal_meter.asc):
- Uses the 3-bit Flash ADC from Round 1 Question 3:
  - Eight equal `10 kΩ` E24 resistors (`R1–R8`) connected in series from `VREF = 3.2 V` to ground (`0 V`), generating reference thresholds at `0.4 V`, `0.8 V`, `1.2 V`, `1.6 V`, `2.0 V`, `2.4 V`, and `2.8 V`.
  - Seven open-loop `UniversalOpAmp2` comparators (`U1–U7`) comparing `VIN` (`PWL file=meter.txt`) against each ladder threshold to drive thermometer outputs `T1–T7` (decoded into `V(digit)` by the test bench).

---

## Output & Decoding

From [`Room_208_octal_meter.log`](Room_208_octal_meter.log), the 42 measured octal digits (`k00`–`k41`) group into 14 three-digit octal ASCII codes:

```text
102 126 173 060 103 124 064 114 137 122 063 064 104 175
 B   V   {   0   C   T   4   L   _   R   3   4   D   }
```

**Recovered Flag:** `BV{0CT4L_R34D}` (stored in [`flag.txt`](flag.txt)).

---

## Files Included
- [`Room_208_octal_meter.asc`](Room_208_octal_meter.asc) — LTspice schematic with 3-bit Flash ADC
- [`Room_208_octal_meter.log`](Room_208_octal_meter.log), [`Room_208_octal_meter.raw`](Room_208_octal_meter.raw), [`Room_208_octal_meter.op.raw`](Room_208_octal_meter.op.raw), [`Room_208_octal_meter.db`](Room_208_octal_meter.db) — Simulation output files
- [`meter.txt`](meter.txt) — Challenge PWL input file
- [`flag.txt`](flag.txt) — Extracted flag
- [`README.txt`](README.txt) — Original challenge instructions
