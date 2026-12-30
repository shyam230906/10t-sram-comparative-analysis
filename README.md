# 10t-sram-comparative-analysis
Transistor-level design, functional verification and comparative performance analysis of three 10T SRAM architectures using Cadence Virtuoso.
# Design and Comparative Performance Analysis of 10T SRAM Architectures

## Project Overview

This project focuses on the transistor-level implementation and comparative performance analysis of two 10-transistor (10T) SRAM architectures using Cadence Virtuoso.

The study investigates the influence of transistor topology, sizing, read and write access mechanisms on switching speed, power consumption and memory stability.

## Architectures Implemented

### 1. PNN-Based 10T SRAM

- Pulse-controlled read-assist mechanism
- Write data-aware control scheme
- Complementary storage nodes
- Transistor sizing optimization
- Hold and read static noise margin analysis

### 2. High-Speed Low-Power 10T SRAM (HS10T)

- Schmitt-trigger-based storage circuit
- Stacked NMOS pull-down structure
- Separate read and write access paths
- Read bitline precharge mechanism
- High-speed switching operation

## Tools Used

- Cadence Virtuoso
- Cadence Analog Design Environment (ADE)
- Cadence ViVA Waveform Viewer

## Design Methodology

1. Study of existing 10T SRAM architectures
2. Transistor-level schematic implementation
3. Testbench development
4. Control signal generation using VPWL sources
5. Functional verification
6. Transistor sizing and optimization
7. Propagation delay measurement
8. Power consumption analysis
9. Comparative performance evaluation

## Functional Verification

The following memory operations were investigated through transient simulations:

- Write 0
- Write 1
- Hold operation
- Read 0
- Read 1
- Sequential write-hold-read operations

## Performance Analysis

| Parameter | PNN-Based 10T SRAM | HS10T SRAM |
|---|---:|---:|
| Transistor count | 10 | 10 |
| Documented logic HIGH | 1.0 V | 1.2 V |
| Rising propagation delay | 68.608 ps | 35.418 ps |
| Falling propagation delay | 52.278 ps | 12.81 ps |
| Average propagation delay | 60.443 ps | 24.114 ps |

The HS10T architecture exhibited lower propagation delay under the documented simulation conditions.

Since the architectures were simulated with different voltage levels and operating sequences, these results should not be interpreted as a normalized comparison under identical conditions.

## Transistor Sizing Optimization

The PNN-based SRAM was optimized by modifying the transistor widths to reduce storage-node disturbance during read operations.

| Transistor | Final Width |
|---|---:|
| Pull-up transistor | 120 nm |
| Pull-down transistor | 720 nm |
| Access transistor | 120 nm |

The documented read LOW voltage improved to approximately 44–48 mV after transistor sizing optimization.

## Repository Structure

    10t-sram-comparative-analysis/
    |
    |-- schematics/
    |-- Simulation/
    |-- docs/
    |-- README.md

## Skills Demonstrated

- CMOS transistor-level circuit design
- SRAM cell architecture
- Analog and digital circuit simulation
- Testbench development
- Transistor sizing optimization
- Static noise margin analysis
- Propagation delay analysis
- Power analysis
- Technical documentation

## Project Documentation

The detailed project report, circuit schematics and simulation waveforms are available in the respective repository folders.

## Project Scope

This repository contains schematic screenshots, simulation results and technical documentation. The original editable Cadence design files are currently unavailable.

The project focuses on schematic-level implementation and simulation.

## References

1. M.-H. Sheu et al., "A 0.3 V PNN Based 10T SRAM with Pulse Control Based Read-Assist and Write Data-Aware Schemes for Low Power Applications," Sensors, 2021.
   https://doi.org/10.3390/s21196591

2. K. Sooraj and M. Yasim Khan, "A High Speed Low Power 10T SRAM with High Robustness," IJERA, 2025.
