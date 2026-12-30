# Design and Comparative Performance Analysis of 10T SRAM Architectures

## Project Overview

This project focuses on the transistor-level implementation and comparative performance analysis of two 10-transistor (10T) SRAM architectures using Cadence Virtuoso.

The study investigates the influence of transistor topology, sizing, and read and write access mechanisms on switching speed, power consumption and memory stability.

## Project Objectives

- Implement two different 10T SRAM architectures at the transistor level.
- Verify write, hold and read operations through transient simulations.
- Investigate the effect of transistor sizing on memory stability.
- Measure rising and falling propagation delays.
- Analyse static noise margin and power consumption.
- Evaluate architectural trade-offs for high-speed and low-power VLSI applications.

## Tools Used

- Cadence Virtuoso
- Cadence Analog Design Environment (ADE)
- Cadence ViVA Waveform Viewer

## Architectures Implemented

### 1. PNN-Based 10T SRAM

#### Architectural Features

- Pulse-controlled read-assist mechanism
- Write data-aware control scheme
- Complementary storage nodes
- Transistor sizing optimization
- Hold and read static noise margin analysis

#### Circuit Schematic

![PNN Based 10T SRAM](schematics/PNN%20Based%2010T%20SRAM.jpg)

### 2. High-Speed Low-Power 10T SRAM (HS10T)

#### Architectural Features

- Schmitt-trigger-based storage circuit
- Stacked NMOS pull-down structure
- Separate read and write access paths
- Read bitline precharge mechanism
- High-speed switching operation

#### Circuit Schematic

![High Speed Low Power 10T SRAM](schematics/High%20Speed%20Low%20Power%2010T%20SRAM.jpg)

## Design Methodology

1. Study of existing 10T SRAM architectures
2. Transistor-level schematic implementation
3. Testbench development
4. Control signal generation using VPWL sources
5. Functional verification through transient analysis
6. Transistor sizing and optimization
7. Static noise margin analysis
8. Propagation delay measurement
9. Power consumption analysis
10. Comparative performance evaluation

## Functional Verification

The following memory operations were investigated through transient simulations:

- Write 0
- Write 1
- Hold operation
- Read 0
- Read 1
- Sequential write-hold-read operations

### PNN-Based 10T SRAM

#### Write 0 Operation

![PNN Write 0](Simulation/Write%200%20-%20PNN%20Based%2010T%20SRAM.jpg)

#### Write 1 Operation

![PNN Write 1](Simulation/Write%201%20-%20PNN%20Based%2010T%20SRAM.jpg)

#### Hold Operation

![PNN Hold 1](Simulation/Hold%201%20-%20PNN%20Based%2010T%20SRAM.jpg)

#### Read Operation

![PNN Read 0](Simulation/Read%200%20-%20PNN%20Based%2010T%20SRAM.jpg)

### High-Speed Low-Power 10T SRAM

#### Write 0 Operation

![HS10T Write 0](Simulation/Write%200%20-%20High%20Speed%20Low%20Power%2010T%20SRAM.jpg)

#### Write 1 Operation

![HS10T Write 1](Simulation/Write%201%20-%20High%20Speed%20Low%20Power%2010T%20SRAM.jpg)

#### Hold and Read Operation

![HS10T Hold and Read](Simulation/Hold%20and%20read%201%20-%20High%20Speed%20Low%20Power%2010T%20SRAM.jpg)

## Transistor Sizing Optimization

Transistor sizing optimization was performed on the PNN-based 10T SRAM to investigate and reduce storage-node disturbance during read operations.

### Final Transistor Sizing

| Transistor | Final Width |
|---|---:|
| Pull-up transistor (WPU) | 120 nm |
| Pull-down transistor (WPD) | 720 nm |
| Access transistor (WACC) | 120 nm |

The documented read LOW voltage improved to approximately 44–48 mV after transistor sizing optimization.

## Static Noise Margin Analysis

The stability characteristics of the PNN-based 10T SRAM were investigated under hold and read conditions.

### Hold Static Noise Margin (HSNM)

![Hold SNM](Simulation/Hold%20SNM%20-%20PNN%20Based%2010T%20SRAM.jpg)

### Read Static Noise Margin (RSNM)

![Read SNM](Simulation/Read%20SNM%20-%20PNN%20Based%2010T%20SRAM.jpg)

## Propagation Delay Analysis

Propagation delay measurements were performed to evaluate the switching characteristics of both SRAM architectures.

### PNN-Based 10T SRAM

#### Rising Propagation Delay

![PNN Rising Delay](Simulation/Prop%20delay%20-%20Rising%20delay%20-%20PNN%20Based%2010T%20SRAM.jpg)

#### Falling Propagation Delay

![PNN Falling Delay](Simulation/Prop%20delay%20-%20Falling%20Delay%20-%20PNN%20Based%2010T%20SRAM.jpg)

### High-Speed Low-Power 10T SRAM

#### Rising Propagation Delay

![HS10T Rising Delay](Simulation/Prop%20delay%20-%20Rising%20delay%20-%20High%20Speed%20Low%20Power%2010T%20SRAM.jpg)

#### Falling Propagation Delay

![HS10T Falling Delay](Simulation/Prop%20delay%20-%20Falling%20Delay%20-%20High%20Speed%20Low%20Power%2010T%20SRAM.jpg)

## Power Consumption Analysis

Power consumption was investigated through circuit simulations to study the power characteristics of both SRAM architectures.

### PNN-Based 10T SRAM

![PNN Power Output](Simulation/Power%20Output%20-%20PNN%20Based%2010T%20SRAM.jpg)

### High-Speed Low-Power 10T SRAM

![HS10T Power Output](Simulation/Power%20Output%20-%20High%20Speed%20Low%20Power%2010T%20SRAM.jpg)

## Comparative Performance Analysis

| Parameter | PNN-Based 10T SRAM | HS10T SRAM |
|---|---:|---:|
| Transistor count | 10 | 10 |
| Documented logic HIGH | 1.0 V | 1.2 V |
| Rising propagation delay | 68.608 ps | 35.418 ps |
| Falling propagation delay | 52.278 ps | 12.810 ps |
| Average propagation delay | 60.443 ps | 24.114 ps |

### Key Observations

- Both SRAM architectures were implemented using 10 transistors per memory cell.
- The HS10T architecture exhibited lower measured rising and falling propagation delays.
- The measured average propagation delay of the HS10T architecture was approximately 60.1% lower than that of the PNN-based architecture.
- Transistor sizing optimization reduced storage-node disturbance in the PNN-based SRAM.
- The separate read and write access mechanisms of the HS10T architecture are intended to improve memory operation and stability.

### Comparison Limitations

The architectures were simulated using different documented voltage levels and operating sequences. Therefore, the measured results represent their respective simulation conditions and should not be interpreted as a normalized comparison under identical conditions.

## Repository Structure

    10t-sram-comparative-analysis/
    |
    |-- schematics/
    |   |-- PNN Based 10T SRAM.jpg
    |   |-- High Speed Low Power 10T SRAM.jpg
    |
    |-- Simulation/
    |   |-- Write operation waveforms
    |   |-- Read operation waveforms
    |   |-- Hold operation waveforms
    |   |-- Static noise margin results
    |   |-- Propagation delay results
    |   |-- Power analysis results
    |
    |-- docs/
    |   |-- VLSI_10T_SRAM_Architecture_Individual_Case_Study.pdf
    |
    |-- README.md

## Project Documentation

- [Complete Project Report](docs/VLSI_10T_SRAM_Architecture_Individual_Case_Study.pdf)
- [Circuit Schematics](schematics/)
- [Simulation Results](Simulation/)

The detailed project report contains circuit architectures, control signal tables, VPWL input configurations, transistor sizing details, functional verification waveforms and performance measurements.

## Skills Demonstrated

- CMOS transistor-level circuit design
- SRAM memory architecture
- Cadence Virtuoso schematic design
- Testbench development
- Transient and DC analysis
- Transistor sizing optimization
- Static noise margin analysis
- Propagation delay measurement
- Power consumption analysis
- Comparative circuit performance evaluation
- Technical documentation

## Project Scope and Limitations

This project focuses on schematic-level implementation and simulation-based analysis of two SRAM architectures.

The repository contains circuit schematic screenshots, simulation waveforms and detailed technical documentation. The original editable Cadence design files are currently unavailable.

Physical layout implementation, post-layout parasitic extraction and comprehensive PVT corner analysis are outside the documented scope of this project.

## Future Improvements

- Evaluate both architectures under identical supply voltages and operating conditions.
- Perform process, voltage and temperature (PVT) corner analysis.
- Investigate leakage power and energy per memory operation.
- Quantify hold, read and write static noise margins.
- Perform physical layout implementation.
- Conduct DRC, LVS and post-layout simulations.
- Extend the SRAM bit-cell designs into a memory array.

## References

1. M.-H. Sheu et al., "A 0.3 V PNN Based 10T SRAM with Pulse Control Based Read-Assist and Write Data-Aware Schemes for Low Power Applications," Sensors, vol. 21, no. 19, 2021.

   https://doi.org/10.3390/s21196591

2. K. Sooraj and M. Yasim Khan, "A High Speed Low Power 10T SRAM with High Robustness," International Journal on Emerging Research Areas (IJERA), vol. 3, no. 1, 2025.

## Author

**Shyam Sundar A**

B.Tech - Electronics and Communication Engineering

Vellore Institute of Technology (VIT), Vellore
