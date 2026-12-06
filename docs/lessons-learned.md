# Lessons learned

A running log of surprises, corrections and decisions. One entry per event,
newest at the bottom of each phase.

## Phase 0: Scoping

- Reduced the project from 4 to 2 channels to secure feasibility. The core
  topic (noise, EMC, 6-layer routing) is unchanged.
- Added a crosstalk requirement (A4), which becomes easy to test with 2 channels.

## Phase 1: Component selection

- **Targets must follow the datasheet.** The original A1 (< 2 µVrms) and A2
  (> 100 dB) could not be met at the same ADC setting. Table 7-1 of the
  ADS131M02 datasheet shows noise depends on both gain and data rate
  (data rate = 4.096 MHz / OSR). Targets were redefined at a stated gain and rate.
- **No external reference needed.** The ADS131M02 has an internal reference, so
  the planned precision reference was dropped.
- **Analog rail set to 3.0 V**, not 3.3 V: the ADC noise figures are given at a
  3.0 V analog supply, and a 3.3 V input leaves little LDO headroom.
- **Corrected assumption on anti-aliasing.** For a delta-sigma ADC, the digital
  filter already removes most out-of-band signal. The analog RC filter mainly
  has to attenuate around the internal modulator frequency (about 4 MHz) and
  limit high-frequency noise. Recommended values must be read in the datasheet
  (to do before freezing the schematic).
- Open decision: dedicated 8.192 MHz oscillator or MCU clock for the ADC.

## Phase 2.1: Differential RC input filter (LTspice)

Simulation file: `simulation/01_rc_antialias.cir`

![RC filter schematic](../images/2.1_rc_filter_schematic.svg)

Circuit: 2 × 499 Ω in series with the signal, Cdiff = 10 nF between the two legs,
Ccm = 1 nF from each leg to ground. The effective differential capacitance is
10 nF + (1 nF in series with 1 nF = 0.5 nF) = 10.5 nF.

### Frequency response

![Frequency response with cursor at -3 dB](../images/2.1_rc_response.png)

| Quantity | Simulation (cursor) | Hand calculation |
|---|---|---|
| Frequency at the cursor | 15.488 kHz | |
| Gain at the cursor | -3.096 dB | -3.010 dB at fc |
| Phase at the cursor | -45.56° | -45° at fc |
| Cutoff frequency fc | 15.19 kHz (derived from the phase, fc = f / tan 45.56°) | 15.19 kHz, 1 / (2π × 998 Ω × 10.5 nF) |

- The cursor sits slightly above the exact -3 dB point, which explains -3.096 dB
  instead of -3.010 dB. Both gain and phase are consistent with a first-order
  low-pass filter at about 15.2 kHz.
- Attenuation at 4 MHz: about -48 dB (first-order formula, **not read on the
  plot**; to confirm with the cursor).
- The plot shows two curves: gain (left axis, dB) and phase (right axis, degrees).
  Reading the wrong one is an easy mistake.

### Noise

![Filter noise density and total RMS noise](../images/2.1_rc_noise.png)

- Total filter noise = **625.19 nVrms** (1 Hz to 1 MHz). The kT/C estimate gives
  about 628 nVrms; the small difference comes from the 1 MHz upper limit.
- The noise plateau at low frequency is about 4 nV/√Hz, which matches the thermal
  noise of 2 × 499 Ω in series (4.07 nV/√Hz).
- **Total noise depends on C, not on R** (kT/C law): a larger R makes more noise
  per hertz but cuts the bandwidth by the same factor.
- In the 0.1 Hz to 1 kHz band, the filter contributes about 0.13 µVrms, small
  against the ADC noise (1.82 µVrms at gain 16, 4 kSPS). This ignores noise
  folding from the 1 to 15 kHz range; to be checked in measurement.

### Common-mode behaviour

Matched components, common-mode drive (V2 in phase with V1):

![Matched case: numerical zero](../images/2.1_cm_matched.png)

- The differential output is only numerical noise (between -300 dB and -660 dB):
  it means "zero", not a physical value.

Mismatch on one common-mode capacitor (Ccm2 = 1.05 nF, +5 %):

![5 % mismatch case](../images/2.1_cm_mismatch.png)

| Quantity | Simulation (cursor) | Hand calculation |
|---|---|---|
| Differential output at 1.013 kHz | **-82.02 dB** | about -82.0 dB |
| Phase | 85.99° (close to 90°, derivative-like behaviour) | 90° |

- Hand calculation: 2π × 1.013 kHz × 499 Ω × 50 pF × 0.5 V, about 7.9 × 10⁻⁵ V,
  i.e. -82 dB re 1 V. The simulation matches.
- The conversion rises at 20 dB per decade at low frequency, then flattens
  above about 10 kHz (the flattening was not derived by hand).
- Conclusion: use C0G/NP0 capacitors at 1 % or better, keep Cdiff much larger
  than Ccm, and route both legs symmetrically.

### What the simulation does not cover

- Ideal components (no ESR, tolerance or temperature drift, no PCB parasitics).
- The ADC input (switched capacitors) is not modelled.
- Only resistors generate noise in this model.
- The ADC's own common-mode rejection is not included.
- Resistor tolerance would add a similar mismatch effect (not simulated).

## Process lessons

- Pasting file content into the Windows terminal runs it as commands. Always
  open a file in an editor (or download it) instead.
- Windows `cmd` has no `touch`; use `type nul > file`.
- Compare every simulation with a hand calculation before trusting it.
- Simulating a "perfect" case can return numerical zero (below -300 dB): do not
  read it as a physical result.

## Open questions

- Which PGA gain is used for the final noise measurement (A1)?
- Exact RC values recommended by the ADS131M02 datasheet for the input stage.
- LTspice models available for the chosen buck and LDO.
