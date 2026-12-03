# Component choices (Phase 1)

**Status:** draft v0.1
**Rule:** every part below must be checked against its latest datasheet and
current stock (LCSC / Mouser / DigiKey) before it goes on the schematic.
Items marked **[verify]** come from general knowledge, not from a datasheet
read for this project.

## 1. ADC

| Option | Channels | Resolution | Max rate | Reference | Comment |
|---|---|---|---|---|---|
| **ADS131M02 (TI)** | 2, simultaneous | 24 bit | 64 kSPS | Internal 1.2 V | Matches the spec, small (TSSOP-20 / WQFN-20), PGA 1 to 128, SPI, 3.3 V supply. Designed for energy metering. |
| ADS131M04 (TI) | 4, simultaneous | 24 bit | 64 kSPS | Internal | Same family, 2 unused channels, higher cost |
| ADS131A02 (TI) **[verify]** | 2, simultaneous | 24 bit | 128 kSPS | External | Better noise, more demanding (external reference, more supplies) |
| AD7768 (ADI) **[verify]** | 8, simultaneous | 24 bit | 256 kSPS | External | Overkill and expensive for this project |

**Choice: ADS131M02.** Same family as the 4-channel part, so the 4-channel
version stays possible later.

### Key points from the datasheet (to confirm in Table 7-1)

- 2 simultaneously sampling differential inputs, programmable rate up to 64 kSPS
- Dynamic range 102 dB at gain 1 / 4 kSPS, 80 dB at gain 64 / 4 kSPS
- Noise depends on data rate (OSR) and gain, not on power mode
- Needs an external CLKIN (8.192 MHz typical): a clean clock source is part of the design

### Consequences for the spec

- **No external precision reference is needed**: the ADC uses an internal one.
  The "precision reference" in the architecture is dropped (fewer parts, less area).
- **A1 / A2 were re-defined using datasheet Table 7-1.** At gain 1 and 4 kSPS
  the noise is 5.35 µVrms, above the old A1 target. At gain 16 and 4 kSPS it is
  1.82 µVrms, with a range of ±75 mV. See `specs.md` section 3.

## 2. Power chain

| Block | Candidate | Why | Check |
|---|---|---|---|
| Protection | PTC fuse 0.5 A + TVS + P-MOSFET reverse protection | USB-C robustness | **[verify]** values |
| Buck 5 V to 3.3 V | TPS62130 / TPS62A02 class, or LT8607 class **[verify]** | Small, 2 to 3 MHz switching, easy to simulate | LTspice model available? |
| Analog LDO | **LT3042** (ADI) | Ultra-low noise (sub-µV class), high PSRR **[verify]** | LTspice model, 3.3 V output |
| Digital LDO (optional) | 3.3 V directly from the buck | Saves one part | Ripple vs MCU tolerance |

Notes:
- The analog LDO output is set to **3.0 V**: the ADS131M02 noise figures are
  specified with a 3.0 V analog supply, and a 3.3 V input leaves little headroom
  for a 3.3 V output. **[verify]** LT3042 dropout at the real load current.
- Choose the buck switching frequency so the ripple and its harmonics fall
  away from the ADC's useful band.

## 3. Microcontroller

| Option | Comment |
|---|---|
| **STM32G431 / G474** | USB Full-Speed device built in (no external PHY), SPI, timers, HSI48 for crystal-less USB, small packages |
| STM32H7 | Overkill, larger, more power, noisier |
| RP2040 | Cheaper, but weaker documentation on analog-friendly layout and different ecosystem |

**Choice: STM32G431** (G474 if more RAM/peripherals are wanted). It needs a
3.3 V rail, SWD header and 100 nF + 4.7 µF decoupling per supply pin group.

## 4. USB-C interface

- USB-C receptacle (16-pin, USB 2.0 only)
- 5.1 kΩ resistors on CC1/CC2 (sink)
- ESD protection on D+/D- (e.g. USBLC6-2SC6 class **[verify]**)
- 90 Ω differential pair, 22 Ω series resistors if required by the MCU datasheet **[verify]**

## 5. Clock for the ADC

The ADC needs CLKIN. Two options:
1. MCU timer or MCO output: cheap but the clock edges come from the noisy digital area.
2. **Dedicated 8.192 MHz oscillator in the analog zone (recommended)**: cleaner, one more part.

Decision to take in Phase 3, after the first noise estimate.

## 6. Other parts

- Anti-alias filter: first-order RC (differential + common mode) before each input; values from LTspice (Phase 2).
- Test points: 3V3_A, 3V3_D, 5V, SW node (buck), GND, CLKIN, SPI lines.
- LEDs: power, activity.
- Connector for sensors: 2 × 4-pin (IN+, IN-, GND, shield).

## 7. Preliminary cost estimate (to be completed with real prices)

| Item | Estimate |
|---|---|
| ADC | to fill |
| MCU | to fill |
| LDO + buck | to fill |
| Passives + connectors | to fill |
| 6-layer PCB (5 pcs, impedance control) | to fill |
| Target (X1) | < 50 € |

## 8. Open questions

- Which gain setting is used for the noise target A1?
- Dedicated oscillator or MCU clock for the ADC?
- LTspice models: which parts have official models?
- Is the board assembled by the manufacturer or by hand (affects package choices)?
