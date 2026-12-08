# Analog Signal Conditioning Module

An analog signal conditioning circuit designed and simulated in LTspice using a TL071 JFET-input operational amplifier. The module amplifies weak analog signals and attenuates unwanted high-frequency interference using a non-inverting amplifier followed by a first-order passive RC low-pass filter.

## Project Overview

Signal conditioning prepares analog signals for subsequent processing in embedded systems, instrumentation and sensor interfaces. This project explores amplifier design, frequency response, component selection and SPICE-based verification.

### Key Specifications

| Parameter | Design value |
| --- | --- |
| Operational amplifier | TL071 |
| Amplifier topology | Non-inverting |
| Closed-loop voltage gain | 11 V/V |
| Nominal gain | 20.83 dB |
| Filter topology | First-order passive RC low-pass |
| Cutoff frequency | 1.59 kHz |
| Filter roll-off | -20 dB/decade |
| Supply voltage | ±15 V |
| Typical simulation input amplitude | 100 mV peak |
| TL071 nominal gain-bandwidth product | 3 MHz |
| Simulation software | LTspice |

## System Architecture

```mermaid
flowchart LR
    A[Analog Input] --> B[TL071 Non-Inverting Amplifier]
    B --> C[RC Low-Pass Filter]
    C --> D[Conditioned Output]
    E[Dual Supply ±15 V] --> B
```

## Working Principle

### 1. Non-Inverting Amplifier

The TL071 uses negative feedback to amplify the input signal. The closed-loop voltage gain is determined by the feedback resistor R2 and the resistor R1 connected to ground.

$$
A_v = 1 + \\frac{R_2}{R_1}
$$

With R1 = 10 kΩ and R2 = 100 kΩ:

$$
A_v = 1 + \\frac{100}{10} = 11
$$

A 100 mV peak input therefore produces an ideal 1.1 V peak signal at the amplifier output, before filter attenuation.

### 2. RC Low-Pass Filter

The amplifier output passes through a 10 kΩ series resistor and a 10 nF shunt capacitor. The filter attenuates high-frequency components while retaining lower-frequency signals.

$$
f_c = \\frac{1}{2\\pi RC}
$$

$$
f_c = \\frac{1}{2\\pi(10,000)(10\\times10^{-9})} \\approx 1.59\\text{ kHz}
$$

At the cutoff frequency, the ideal filter amplitude is approximately 70.7% of its low-frequency value. Above the cutoff, the asymptotic attenuation rate is 20 dB per decade.

### 3. Overall Transfer Function

Assuming an ideal amplifier and negligible output loading:

$$
H(s) = \\frac{11}{1+sRC} = \\frac{11}{1+10^{-4}s}
$$

## Components

| Reference | Component | Value | Quantity |
| --- | --- | --- | --- |
| U1 | JFET-input operational amplifier | TL071 | 1 |
| R1 | Gain-setting resistor | 10 kΩ | 1 |
| R2 | Feedback resistor | 100 kΩ | 1 |
| R3 | Filter resistor | 10 kΩ | 1 |
| C1 | Filter capacitor | 10 nF | 1 |
| V1 | Input signal source | 100 mV peak (simulation) | 1 |
| V2, V3 | DC supply sources | +15 V, -15 V | 2 |

## Simulation and Results

The project report documents five simulation tests:

- DC operating-point analysis
- Pass-band transient analysis
- Stop-band transient analysis
- AC frequency sweep of the amplifier
- AC frequency sweep of the complete signal chain

The following results are taken from the project report, rather than independently rerunning the simulations.

| Parameter | Theoretical | Reported simulation |
| --- | ---: | ---: |
| Voltage gain | 11 | 10.945 |
| Filter cutoff frequency | 1.59 kHz | 1.59 kHz |
| Complete chain cutoff frequency | 1.59 kHz | 1.59 kHz |
| Output amplitude at 0.1 × cutoff | 1.1 V (rounded) | 1.0945 V |
| Output amplitude at 10 × cutoff | 109.5 mV | 109.47 mV |
| DC output offset | — | Approximately 0 mV |

The reported results demonstrate low-frequency amplification and attenuation of signals above the filter cutoff. See the [full project report](125EC0008_ASC_Report.pdf) for simulation plots, design calculations and component comparisons.

## Repository Structure

```text
.
├── signal_conditioning.asc       # LTspice circuit schematic
├── TL071.sub                     # TL071 SPICE macromodel
├── signal_conditioning.raw       # Saved simulation waveform data
├── signal_conditioning.op.raw    # Saved operating-point data
├── signal_conditioning.log       # Simulation log
├── 125EC0008_ASC_Report.pdf       # Complete project report
├── 125EC0008_ASC_Report.docx      # Editable project report
└── README.md
```

## Getting Started

### Requirements

- [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html)

### Running the Simulation

1. Clone or download this repository.
2. Open `signal_conditioning.asc` in LTspice.
3. Keep `TL071.sub` in the same directory as the schematic. The included directive loads the model:

   ```spice
   .lib TL071.sub
   ```

4. Click **Run** to execute the simulation.
5. Probe the input, amplifier output and `OUT` node to view the waveforms.

### Simulation Configurations

The supplied schematic currently has the stop-band transient analysis enabled, using an input frequency of 15.9 kHz.

**Pass-band transient analysis:** Change the input source to approximately 159 Hz.

```spice
SINE(0 100m 159)
```

**Stop-band transient analysis:** Set the input source to 15.9 kHz.

```spice
SINE(0 100m 15.9k)
.tran 0 5m 0 1u
```

**AC frequency response:** Disable the transient command and enable the existing AC sweep directive. The input source already has an AC amplitude of 1.

```spice
.ac dec 200 1 10Meg
```

Plot the amplifier output and `OUT` to compare the two stages.

**DC operating point:** Enable the following directive instead of the transient or AC sweep.

```spice
.op
```

## Design Limitations and Future Improvements

- The first-order filter offers limited rejection of interference close to its cutoff frequency.
- Real component tolerances can affect the gain and cutoff frequency.
- Physical TL071 devices may exhibit input offset, bias current and other non-ideal characteristics.
- Output loading may change the passive filter response.
- A second-order active Sallen-Key Butterworth filter could improve the roll-off to -40 dB/decade.
- Supply decoupling and hardware testing should be included in a physical prototype.

This repository documents a simulation-based design. Physical hardware performance has not been established by the supplied project files.

## References

- [Texas Instruments — TL071](https://www.ti.com/product/TL071)
- [Analog Devices — LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html)
- [All About Circuits — Operational Amplifiers](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-8/)
- Sedra and Smith, *Microelectronic Circuits*
- [Project report](125EC0008_ASC_Report.pdf)

## Author

**Aiden Stalin** — Electronics and Communication Engineering, NIT Rourkela.
