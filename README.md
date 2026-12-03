# DAQ-6L: 2-Channel 24-bit Precision Data Acquisition Board

**Version:** 1.1 (scope reduced from 4 to 2 channels)
**Phase:** 0 (scoping)
**Tools:** Altium Designer (design/routing), LTspice (simulation)

## 1\. Purpose

A 2-channel differential precision data acquisition board, powered over USB-C,
designed to demonstrate good analog performance next to a switching power
supply and a fast microcontroller.

Central question: how can digital noise and analog precision coexist on a
single board?

## 2\. Requirements

|ID|Requirement|Target|How to verify|
|-|-|-|-|
|**Functional**||||
|F1|Number of channels|2 differential channels, simultaneous sampling|ADC datasheet, test with 2 signals|
|F2|Resolution|24 bits|ADC selection|
|F3|Sampling rate|1 to 32 kSPS, selectable|Firmware test|
|F4|Input range|±1.2 V (to be confirmed with the chosen ADC)|Applied DC signal|
|F5|Host interface|USB Full-Speed, continuous data streaming|Python receiver script|
|**Analog performance**||||
|A1|Noise floor, inputs shorted|< 2 µVrms, 0.1 Hz to 1 kHz|Histogram + FFT|
|A2|SNR / ENOB|> 100 dB / > 16 effective bits|1 kHz sine, clean generator|
|A3|No visible switching spur|Buck frequency peak < noise floor + 6 dB|FFT at the buck frequency|
|A4|Channel crosstalk|< -100 dB (to be confirmed)|Signal on channel 1, channel 2 shorted|
|**Power**||||
|P1|Input|USB-C, 5 V|Measurement|
|P2|Power consumption|< 0.8 W|Current measurement|
|P3|Buck efficiency|> 85 % at nominal load|LTspice, then measurement|
|P4|Rails|3.3 V digital; 3.3 V or 5 V analog (LDO)|Bring-up|
|P5|Analog rail noise|< 10 µVrms (LDO output)|Simulation|
|**EMC**||||
|E1|Conducted emissions|CISPR 32 class B pre-compliance, 150 kHz to 30 MHz|LISN, or LTspice estimate|
|E2|Radiated emissions|Near-field scan, no hot spots outside the buck area|Near-field probe|
|**Mechanical / PCB**||||
|M1|Board size|50 × 40 mm max (to be confirmed at placement)|Altium|
|M2|Layer count|6 layers, controlled impedance|Stackup|
|M3|USB differential pair|90 Ω ±10 %|Impedance Calculator|
|M4|Environment|Lab use, 0 to 50 °C|No verification|
|**Project**||||
|X1|Target cost|< 50 € (parts + 1 assembled board)|BOM|

## 3\. Planned architecture

* USB-C 5 V input with protection (TVS, resettable fuse, reverse-polarity protection)
* Synchronous buck converter, followed by an ultra-low-noise LDO (e.g. LT3042) for the analog rail
* 24-bit delta-sigma ADC, 2 channels (ADS131M02 considered) + precision voltage reference
* STM32 MCU (G4 or H7), SPI to the ADC, USB Full-Speed to the PC

## 4\. 6-layer stackup (provisional)

|Layer|Role|
|-|-|
|L1|Signals + components|
|L2|Continuous ground plane|
|L3|Inner signals / analog power|
|L4|Digital power|
|L5|Ground plane|
|L6|Signals + components|

## 5\. Out of scope

USB High-Speed, external memory, galvanic isolation, official certification.
These are possible extensions but would make the project heavier.

## 6\. Key design decisions

* **Noise first:** every layout choice is judged by its effect on A1 and A3.
* **Simulate before drawing:** buck and LDO values come from LTspice.
* **Reduction from 4 to 2 channels** to secure feasibility (the core of the
project, noise/EMC/routing, is unchanged).

## 7\. Provisional values (to confirm in phase 1)

F4, A1, A2 and A4 depend on the chosen ADC. Compare them with its datasheet
and adjust.

## 8\. Demonstration sensor (to be chosen)

Not imposed: validation (A1, A2) is done with shorted inputs and a signal
generator. Options: 2-axis accelerometer, strain-gauge bridge + temperature
sensor, or a test signal only.

## 9\. Repository structure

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

