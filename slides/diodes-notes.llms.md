# Diodes and Rectifiers

BME253L - Fall 2025

Author

Affiliation

Dr. Mark Palmeri, M.D., Ph.D.

Duke University

Published

November 12, 2025

## Overview

- Diodes: Basic operation and characteristics

- Types of diodes: Zener, Schottky, LED, etc.

- Rectifiers: Half-wave and full-wave

## Diode Basics

- [Electronics Tutorials: Diodes](https://www.electronics-tutorials.ws/diode)

- A diode is a semiconductor device that allows current to flow in one direction only.

![](images/diode_overview.webp)

Diode Overview

- **Forward Region**: Positive voltage on the anode allows current flow; exponentially increases with voltage.

- **Reverse Region**: Positive voltage on the cathode blocks current flow; very small leakage current.

- **Breakdown Region**: Sudden increase in current at high reverse voltage (Zener breakdown).

## Types of Diodes

- **Zener Diode**: Used for voltage regulation; operates in reverse breakdown region.

- **Schottky Diode**: Known for low forward voltage drop and fast switching speeds.

- **LED (Light Emitting Diode)**: Emits light when forward biased; used in displays and indicators.

- **Photodiode**: Generates current when exposed to light; used in solar cells and light sensors.

## Modeling Diodes as Switches

![](images/diodes_as_switches.webp)

## Rectifiers

### Half-Wave Rectifier

**Half-Wave Rectifier**: Allows only one half of the AC waveform to pass; simple but inefficient.

![](images/rectifier.webp)

Half-Wave Rectifier

![](images/transformer_rectifier.webp)

Transformer and Rectifier Circuit

## How Much Power in Half-Wave Rectified Signal?

![](images/half_rectified_power.webp)

Half-Wave Rectified Power

$$V_{DC} = \frac{V_{peak}}{\pi} \quad , \quad P_{DC} = \frac{V_{DC}^2}{R} = \frac{V_{peak}^2}{\pi^2 R}$$

![](images/half_wave_rect_w_cap.webp)

Half-Wave Rectifier with Smoothing Capacitor

### Full-Wave Rectifier

- **Full-Wave Rectifier**: Utilizes both halves of the AC waveform; more efficient and provides smoother output.

![](images/full_wave_rectifier.webp)

Full-Wave Rectifier

![](images/full_wave_rectifier_transformer.webp)

Full-Wave Rectifier with Transformer

## Applications of Diodes

- Voltage regulation (Zener diodes)
- Signal demodulation
- Power conversion (rectifiers)
- Light emission (LEDs)
- Photodetection (photodiodes)

### Light Emitting Diodes (LEDs)

![](images/led.webp)

LED

## Voltage Regulation with Zener Diodes

In-class demo…

## Transformers

<https://www.electronics-tutorials.ws/transformer/transformer-basics.html>

## Clipping and Clamping Circuits

- Clipping Circuits: <https://www.electronics-tutorials.ws/diode/diode-clipping-circuits.html>

- Clamping Circuits: <https://www.tutorialspoint.com/electronic_circuits/electronic_clamper_circuits.htm>

## Photodiode Amplifier Circuit

- <https://www.electronics-tutorials.ws/diode/photodiode.html>
