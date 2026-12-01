## 2.1 Overview

The Multi-Sleeper Model is a 3D Finite Elements (FE) model of a railway track. The model uses frequency-dependent dynamic substructuring to calculate the vibration response of a track with an arbitrary number of sleepers. The track module is based on the Multi-Sleeper model from [RailTrackModellingToolbox](https://github.com/jcugnoni-heig/RailTrackModellingToolbox) and was adapted to the ToPNoise rolling noise workflow.

The track module offers two modes of calculation:

- **Predefined inputs:** intended for rolling noise prediction. In this case, the harmonic response of the track is calculated for **vertical and lateral unit forces** applied separately at **predefined contact positions** on the rail. The results are structured for use in the Boundary Elements (BE) and Post-processing modules.
- **Custom inputs:** intended for independent investigations of the track dynamics. The user defines the excitation position and direction, as well as the locations at which the FRFs are extracted. Since this documentation focuses on rolling noise prediction, please refer to the [RailTrackModellingToolbox](https://github.com/jcugnoni-heig/RailTrackModellingToolbox) repository for further details on this mode of execution.

Each macro-element represents one half of the track over one sleeper spacing and includes the rail, rail pad, clamps, half-sleeper, ballast and, optionally, an under-sleeper pad (USP). The complete track consists of 400 sleepers, corresponding to a track length of 240 m for a sleeper spacing of 600 mm. The rail, rail pads, sleepers and USPs are modelled using **3D solid elements**, whereas the ballast and clamps are represented by spring-damper elements.

The structural response of the track is calculated in two main steps:

1. calculation or reuse of the vibration modes of the macro-element (Phase I);
2. assembly of the complete track using dynamic substructuring and calculation of its harmonic response (Phase II).

The main outputs for the rolling noise prediction workflow are:

- **Direct and cross FRFs** at the wheel–rail contact, used to calculate the wheel–rail interaction;
- **Vibration fields over the rail and sleeper surfaces**, used to calculate the acoustic radiation with the Boundary Elements Method;
- **Track Decay Rates (TDR)** in the vertical and lateral directions.

The graphical interface is divided into four tabs:

- **Modes definition**
- **Execution parameters**
- **Parts and materials**
- **Simulation setup**

## 2.2 Modes definition

The **Modes definition** tab defines the parameters used for the modal calculation of the macro-element (Phase I).

![Multi-Sleeper Model — Modes definition tab](images/04-01-track-modes.png)

**1 — Compute eigenmodes**

Select this option to calculate the eigenmodes of the macro-element. A new modal calculation is required when the geometry or material properties of the track are modified.

**2 — Select folder with existing modes**

If **Compute eigenmodes** is not selected, select an existing `Modes` folder. This allows previously calculated modes to be reused without repeating Phase I.

In this case, the track geometry, material properties and modal calculation parameters are taken from the previous simulation.

**3 — Debug mode**

Select this option to keep the terminal windows open after the modal calculation. This keeps the error(s) visible for debugging. **The simulation continues only when the terminal windows are closed manually**.

**4 — Largest frequency (Hz)**

Define the maximum frequency up to which the eigenmodes of the macro-element are calculated. This frequency should be sufficiently higher than the maximum frequency of the harmonic response calculation to ensure convergence of the modal solution. As a general recommendation, use at least **1.5 times the maximum frequency** of the harmonic response calculation.

**5 & 6 — Frequency for freq-dep materials base I and II (Hz)**

The harmonic simulation uses frequency-dependent material properties for the rail pads, ballast and USPs. However, the modal basis calculation requires constant stiffness. Therefore, to account for the frequency variation, the module computes **two modal bases**, each using material properties taken at a given reference frequency:

- **Base I:** modal basis used for the low-frequency range (default reference frequency: 1000 Hz);
- **Base II:** modal basis used for the high-frequency range (default reference frequency: 3500 Hz).

**7 — CutOff frequency between base I and II (Hz)**

Define the frequency separating the two ranges. Base I is used for frequencies up to and including the cut-off frequency, and Base II for frequencies above it. The default cut-off frequency is 3000 Hz.

**8 — Number of CPUs**

Define the number of CPUs allocated to the calculation of each modal basis. The two modal calculations are executed in parallel.

> [!WARNING]
> Give recommendations on optimal CPUs number.


