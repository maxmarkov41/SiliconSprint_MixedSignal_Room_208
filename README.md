# Silicon Sprint: Mixed Signal Design Track — Team Room 208

Repository for **Bits & Volts** (Mixed Signal Design Track) submissions across **Round 1** and **Round 2**, organized by round and attempted question.

---

## Repository Structure

```text
.
├── .gitignore
├── README.md
├── Round_1/
│   ├── Question_1/   # 4-bit DAC
│   ├── Question_2/   # 6-bit Bipolar DAC
│   ├── Question_3/   # 3-bit Flash ADC
│   ├── Question_4/   # 6-bit SAR ADC
│   └── Question_5/   # Song Loop (ADC -> DAC -> Sound)
└── Round_2/
    ├── Question_1/   # Look Closer (Spectrogram)
    ├── Question_2/   # Backwards (Audio Reversal)
    ├── Question_3/   # Hex Painter (Dual 4-bit DAC XY Plot)
    ├── Question_4/   # Octal Meter (3-bit Flash ADC Decoding)
    ├── Question_5/   # Bipolar Beacon (6-bit Bipolar DAC Morse Audio)
    └── Question_6/   # Song Loop (ADC/DAC Audio Spectrogram)
```

---

## Round 1 — Analog & Mixed-Signal Circuits

| Question | Title | Architecture Summary | Simulation File | Documentation |
| :--- | :--- | :--- | :--- | :--- |
| **Question 1** | 4-bit DAC | Binary-weighted inverting summer + unity-gain inverter (2 op-amps, E24 resistors) | [`Room_208_Q1.asc`](Round_1/Question_1/Room_208_Q1.asc) | [README](Round_1/Question_1/README.md) |
| **Question 2** | 6-bit Bipolar DAC | Two 3-bit weighted-summer banks + VREF offset summing stage (3 op-amps, E24 resistors) | [`Room_208_Q2.asc`](Round_1/Question_2/Room_208_Q2.asc) | [README](Round_1/Question_2/README.md) |
| **Question 3** | 3-bit Flash ADC | 8× 10 kΩ resistor ladder + 7 open-loop `UniversalOpAmp2` comparators | [`Room_208_Q3.asc`](Round_1/Question_3/Room_208_Q3.asc) | [README](Round_1/Question_3/README.md) |
| **Question 4** | 6-bit SAR ADC | Binary-weighted guess DAC + level shifter + comparator judge (3 op-amps, E24 resistors) | [`Room_208_Q4.asc`](Round_1/Question_4/Room_208_Q4.asc) | [README](Round_1/Question_4/README.md) |
| **Question 5** | Song Loop | Q4 6-bit SAR ADC + Q2 6-bit bipolar DAC loop (`practice.wav` $\rightarrow$ `out.wav`, 6 op-amps) | [`Room_208_Q5.asc`](Round_1/Question_5/Room_208_Q5.asc) | [README](Round_1/Question_5/README.md) |

---

## Round 2 — Analog CTF Challenges

| Question | Challenge | Method / Circuit Used | Flag | Documentation |
| :--- | :--- | :--- | :--- | :--- |
| **Question 1** | Look Closer | Spectrogram inspection of `hiss.wav` (2–6 kHz band) | `BV{SP3CTRUM}` | [README](Round_2/Question_1/README.md) |
| **Question 2** | Backwards | Audio reversal of `voice.wav` in Audacity | `BV{TIME_FLIP}` | [README](Round_2/Question_2/README.md) |
| **Question 3** | Hex Painter | Two Q1 4-bit DACs plotting `V(outy)` vs `V(outx)` | `BV{NEAT_WAVE}` | [README](Round_2/Question_3/README.md) |
| **Question 4** | Octal Meter | Q3 3-bit Flash ADC decoding `meter.txt` octal ASCII stream | `BV{0CT4L_R34D}` | [README](Round_2/Question_4/README.md) |
| **Question 5** | Bipolar Beacon | Q2 6-bit bipolar DAC generating `beacon_out.wav` Morse audio | `BV{S1XBIT}` | [README](Round_2/Question_5/README.md) |
| **Question 6** | Song Loop | Q5 ADC/DAC chain processing `song.wav`; spectrogram decoding | `BV{WRAP4K}` | [README](Round_2/Question_6/README.md) |

---

## Tools Used

- **LTspice** (Analog Devices) for schematic capture and transient simulation (`.asc`, `.raw`, `.op.raw`, `.log`, `.net`, `.plt`).
- **Audacity** / spectrogram analysis for audio forensics and waveform/spectrogram inspection.
