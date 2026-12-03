# DAQ-6L: 2-Channel 24-bit Precision Data Acquisition Board

**Version:** 1.2 (targets aligned with the ADS131M02 datasheet)
**Phase:** 1 (component selection)
**Tools:** Altium Designer (design/routing), LTspice (simulation)

## Revision history

| Version | Change |
|---|---|
| 1.0 | First draft, 4 channels |
| 1.1 | Scope reduced from 4 to 2 channels |
| 1.2 | ADC chosen (ADS131M02). Noise and SNR targets tied to gain and data rate (datasheet Table 7-1). Analog rail set to 3.0 V. External voltage reference dropped (internal reference used). |

## 1. Purpose

A 2-channel differential precision data acquisition board, powered over USB-C,
designed to demonstrate good analog performance next to a switching power
supply and a fast microcontroller.

Central question: how can digital noise and analog precision coexist on a
single board?

## 2. Requirements

| ID | Requirement | Target | How to verify |
|---|---|---|---|
| **Functional** | | | |
| F1 | Number of channels | 2 differential channels, simultaneous sampling | ADC datasheet, test with 2 signals |
| F2 | Resolution | 24 bits | ADC selection |
| F3 | Sampling rate | 1 to 32 kSPS selectable (noise increases with rate, see section 3) | Firmware test |
| F4 | Input range | ±1.2 V divided by PGA gain (gain 1: ±1.2 V, gain 16: ±75 mV) | Applied DC signal |
| F5 | Host interface | USB Full-Speed, continuous data streaming | Python receiver script |
| **Analog performance** | | | |
| A1 | Noise floor, inputs shorted | < 2.5 µVrms at 4 kSPS, gain 16 (datasheet typical: 1.82 µVrms; goal: stay close to it) | Histogram + FFT |
| A2 | SNR at gain 1 | > 95 dB at 4 kSPS, 1 kHz sine (datasheet: about 102 dB) | Clean generator, FFT |
| A3 | No visible switching spur | Buck frequency peak < noise floor + 6 dB | FFT at the buck frequency |
| A4 | Channel crosstalk | < -100 dB (to be confirmed) | Signal on channel 1, channel 2 shorted |
| **Power** | | | |
| P1 | Input | USB-C, 5 V | Measurement |
| P2 | Power consumption | < 0.8 W | Current measurement |
| P3 | Buck efficiency | > 85 % at nominal load | LTspice, then measurement |
| P4 | Rails | 3.3 V digital (buck); 3.0 V analog (LDO, to confirm headroom) | Bring-up |
| P5 | Analog rail noise | < 10 µVrms (LDO output) | Simulation |
| **EMC** | | | |
| E1 | Conducted emissions | CISPR 32 class B pre-compliance, 150 kHz to 30 MHz | LISN, or LTspice estimate |
| E2 | Radiated emissions | Near-field scan, no hot spots outside the buck area | Near-field probe |
| **Mechanical / PCB** | | | |
| M1 | Board size | 50 × 40 mm max (to be confirmed at placement) | Altium |
| M2 | Layer count | 6 layers, controlled impedance | Stackup |
| M3 | USB differential pair | 90 Ω ±10 % | Impedance Calculator |
| M4 | Environment | Lab use, 0 to 50 °C | No verification |
| **Project** | | | |
| X1 | Target cost | < 50 € (parts + 1 assembled board) | BOM |

## 3. ADC operating points

Input-referred noise (µVrms), inputs shorted, from ADS131M02 datasheet Table 7-1
(fCLKIN = 8.192 MHz, typical, 25 °C). Data rate = 4.096 MHz / OSR.

| OSR | Data rate | Gain 1 | Gain 16 | Gain 32 |
|---|---|---|---|---|
| 1024 | 4 kSPS | 5.35 | 1.82 | 1.20 |
| 512 | 8 kSPS | 7.56 | 2.55 | 1.69 |
| 128 | 32 kSPS | 21.31 | 5.21 | 3.41 |

Trade-off: a higher gain lowers the input-referred noise but reduces the input
range (±1.2 V / gain). A higher data rate increases the noise.
The datasheet noise covers the full digital filter bandwidth; A1 is measured
over 0.1 Hz to 1 kHz, so the measured value may be lower. To be validated.

## 4. Planned architecture

- USB-C 5 V input with protection (TVS, resettable fuse, reverse-polarity protection)
- Synchronous buck converter (5 V to 3.3 V) feeding the digital rail
- Ultra-low-noise LDO (LT3042 class) from the 3.3 V rail to a 3.0 V analog rail
- ADS131M02 (internal reference, no external reference needed)
- Dedicated 8.192 MHz oscillator in the analog zone (decision to confirm in Phase 3)
- STM32G431, SPI to the ADC, USB Full-Speed to the PC
- RC anti-aliasing filter on each differential input

## 5. 6-layer stackup (provisional)

| Layer | Role |
|---|---|
| L1 | Signals + components |
| L2 | Continuous ground plane |
| L3 | Inner signals / analog power |
| L4 | Digital power |
| L5 | Ground plane |
| L6 | Signals + components |

## 6. Out of scope

USB High-Speed, external memory, galvanic isolation, official certification.
These are possible extensions but would make the project heavier.

## 7. Key design decisions

- **Noise first:** every layout choice is judged by its effect on A1 and A3.
- **Simulate before drawing:** buck, LDO and filter values come from LTspice.
- **2 channels** to secure feasibility (the core of the project is unchanged).
- **Targets follow the datasheet:** A1 and A2 are defined at a stated gain and
  data rate, since they cannot be met together at one setting.

## 8. Open points

- Confirm LDO headroom for a 3.0 V analog output from the 3.3 V rail.
- Dedicated oscillator vs MCU clock for the ADC.
- Demonstration sensor (2-axis accelerometer, strain-gauge bridge + temperature
  sensor, or test signal only).

## 9. Repository structure

```
daq-6layer/
├── README.md
├── docs/
│   ├── specs.md
│   ├── component-choices.md
│   └── lessons-learned.md
├── simulation/        # LTspice .asc files
├── hardware/          # Altium project
├── firmware/
├── measurements/
└── images/            # captures for the LinkedIn post
```
