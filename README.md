# Frequency-Engineered PMUT for Ultrasound and Photoacoustic Imaging

This repository contains the presentation developed for the **STMicroelectronics – IME Piezo MEMS Design Challenge**.

The project proposes a novel **frequency-engineered Piezoelectric Micromachined Ultrasonic Transducer (PMUT)** capable of simultaneously supporting conventional ultrasound (US) imaging and photoacoustic (PA) imaging within a single MEMS device.

## Overview

The proposed PMUT operates in two distinct vibrational modes:

- **12 MHz fundamental mode** for ultrasound transmission and reception
- **41 MHz higher-order mode** for broadband photoacoustic reception

By engineering the stress distribution within the multilayer membrane, the device achieves different quality factors for each operating mode without requiring mechanical perforations or multiple transducers.

The architecture enables simultaneous, co-registered anatomical and functional imaging while maintaining a footprint compatible with minimally invasive endoscopic probes.

## Key Features

- Dual-frequency PMUT architecture
- Stress-engineered multilayer membrane with spatially varying Q-factor
- Independent disk and ring electrodes for selective mode excitation and sensing
- Integrated platinum RTD for real-time temperature monitoring
- Lead-free ScAlN piezoelectric layer
- CMOS-compatible fabrication flow
- Fully compatible with STMicroelectronics Lab-in-Fab 8-inch platform

## Numerical Design

The device was designed and validated through multiphysics simulations including:

- Eigenfrequency analysis
- Stationary structural analysis
- Frequency-domain electromechanical simulations
- Pressure acoustics
- Acoustic transmission and reception
- Stress and strain energy analysis
- Quality factor engineering through residual stress optimization

The optimization targeted:

- Fundamental resonance below 12 MHz
- Higher-order resonance above 40 MHz
- Maximum electromechanical coupling
- High ultrasound sensitivity
- Broadband photoacoustic response
- Mechanical robustness

## Performance Highlights

- Ultrasound transmission at **12 MHz**
- Photoacoustic reception at **41 MHz**
- Peak acoustic pressure: **1.45 MPa**
- Acoustic power: **700 μW**
- Ultrasound sensitivity: **21.4 mV/kPa**
- Photoacoustic sensitivity: **71.6 mV/kPa**
- Integrated thermal monitoring for safe therapeutic applications


## Software and Tools

- COMSOL Multiphysics
  - Solid Mechanics
  - Electrostatics
  - Pressure Acoustics
  - Frequency Domain
  - Eigenfrequency Analysis

## Applications

Potential applications include:

- Intravascular ultrasound (IVUS)
- Endoscopic imaging
- Photoacoustic imaging
- Image-guided interventions
- Photothermal therapy
- Biomedical MEMS sensors


## Data Availability

**Data, simulation models, and supporting materials are available upon request from the contributor.**
