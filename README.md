# Smart-Tibial-Implant
# Smart Tibial Implant

**Patient-Specific Tibial Fixation Plate with Mechanical Monitoring**

## Project Overview

This project explores the development of a patient-specific tibial fixation plate using CT-based anatomical reconstruction, CAD modelling, finite element analysis (FEA), and a prototype wireless mechanical monitoring system.

The objective is to investigate the relationship between implant geometry and mechanical response while developing a low-cost sensing prototype.

**Project status:** Academic engineering prototype under development. Not clinically validated or intended for implantation.

## Objectives

- Reconstruct tibial anatomy from CT images using 3D Slicer.
- Design a patient-specific tibial fixation plate using Autodesk Fusion 360.
- Compare solid and lattice-inspired/perforated plate geometries.
- Evaluate mechanical behaviour using static FEA.
- Develop a force-measurement prototype using a load cell, HX711 and ESP32.
- Explore wireless data transmission using Bluetooth Low Energy.

## Development Workflow

1. CT image acquisition and segmentation.
2. Three-dimensional tibia reconstruction.
3. Patient-specific plate CAD development.
4. Solid and patterned geometry comparison.
5. Static finite element analysis.
6. LTspice signal-conditioning simulation.
7. Physical sensing prototype development.

## CAD Design

The `CAD` directory contains the recovered plate model:

| Format | Purpose |
|---|---|
| F3D | Fusion 360 archive |
| STEP | CAD exchange |
| STL | 3D-printing mesh |

The recovered files were generated from an existing STL mesh. Original parametric modelling history has not been recovered.

## Finite Element Analysis

### Preliminary solid vs patterned comparison

| Parameter | Solid plate | Patterned plate |
|---|---:|---:|
| Maximum von Mises stress | 79.073 MPa | 164.862 MPa |
| Maximum displacement | 0.269 mm | 0.404 mm |
| Minimum safety factor | 3.485 | 1.672 |

These preliminary results indicate a stiffness and material-reduction trade-off under the modelled conditions.

### Separate latest study

- Maximum von Mises stress: 128.255 MPa
- Maximum displacement: 0.263 mm
- Maximum equivalent strain: 0.002
- Minimum factor of safety: 6.881

This is a separate simulation with a different support arrangement. Its material assignment and boundary conditions require verification before comparison.

All simulation results depend on the assumed material properties, loading, constraints and mesh. They do not establish clinical safety.

## Electronics and Mechanical Monitoring

The first physical prototype uses:

- 1 kg load cell
- HX711 amplifier and ADC
- ESP32 microcontroller
- Bluetooth Low Energy communication

The load cell measures applied force in a benchtop demonstration. It does not directly measure strain in the fixation plate. A bonded strain gauge would be required for direct local plate-strain measurement.

## LTspice Signal-Conditioning Simulation

The conceptual signal-conditioning circuit produced the following simulation values:

- Bridge differential output: approximately 9.8 mV
- Amplifier output: approximately 0.98 V
- RC filter cutoff: approximately 159 Hz
- 500 Hz test ripple: approximately 3.9 mV peak-to-peak before filtering and 1.2 mV peak-to-peak after filtering

The physical prototype uses the HX711 for load-cell signal acquisition.

## Repository Structure

```text
Smart-Tibial-Implant/
├── CAD/
├── FEA_Results/
│   ├── Solid_Plate/
│   ├── Patterned_Plate/
│   └── Latest_Study/
├── LTspice/
├── Electronics/
├── Images/
├── Documentation/
└── README.md
```

## Tools and Technologies

- 3D Slicer
- Autodesk Fusion 360
- Finite Element Analysis
- LTspice
- ESP32
- HX711
- Load-cell sensing
- 3D printing

## Future Work

- Verify and refine the recovered CAD model.
- Complete bone–plate assembly and mechanical validation.
- Improve FEA boundary conditions and conduct mesh-convergence studies.
- Integrate and calibrate the physical sensing system.
- Develop BLE-based data acquisition and a monitoring dashboard.
- Validate simulation results experimentally.

## Disclaimer

This repository documents an academic biomedical engineering prototype. It is not intended for clinical use, implantation or patient treatment.
:::
Commit message: Update project documentation and technical overview
