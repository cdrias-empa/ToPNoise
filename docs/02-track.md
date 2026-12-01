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
> **TODO**: Give recommendations on optimal CPUs number.

## 2.3 Execution parameters

The **Execution parameters** tab defines the simulation name, output location, computational resources and modal selection parameters used for the harmonic response calculation (Phase II).

![Multi-Sleeper Model — Execution parameters tab](images/04-02-track-execution.png)

### Harmonic simulation parameters

**1 — Simulation name**

Enter a name for the simulation. The name must not contain spaces or path separators (`/` or `\`).

The results are stored in a folder with this name inside the selected output folder.

**2 — Save results to**

Select the folder where the simulation results will be stored.

**3 — Debug mode**

Same as for the modal calculation (see Section 2.2), but applied to the harmonic response calculation.

**4 — Write MED files**

Select this option to additionally export the structural response as MED files for visualization (with ParaView for example). **This increases the computation time and the disk space required to store the results**.

**5 — Number of Jobs**

The frequency range of the harmonic response calculation is divided into frequency bands, each corresponding to a separate job. The jobs are calculated in parallel depending on the available computational resources. Increasing the number of jobs generally improves the approximation of the frequency-dependent material properties.
> [!WARNING]
> **TODO**: Explain the approximation of the frequency-dependent material properties within each frequency band.

**6 — Number of CPUs**

Define the number of CPUs allocated to each job.

> [!NOTE]
> The product of the **Number of Jobs** and the **Number of CPUs** must not exceed the total number of available logical CPUs. If the available RAM or physical CPU cores are insufficient to run all jobs simultaneously, the jobs are executed in batches. For example, 6 jobs × 4 CPUs on a computer with 24 cores run all at once; 12 jobs × 4 CPUs run in two rounds.

> [!WARNING]
> **TODO**: Remove the GUI restriction on Jobs × CPUs. The execution script already supports batching.

**7 — Host server**

Keep the default value `localhost`.

> [!WARNING]
> **TODO**: Remove this field from the GUI.

**8 — Working directory**

Specify the directory where the temporary files required for the calculation are stored. This directory must already exist and have sufficient disk space, as these files can occupy several gigabytes.

> [!WARNING]
> **TODO**: Change the default working directory from /mnt/results/tmp/ back to tmp and give a better estimation of the required storage size for these temporary files.

**9 — Memory limit (MB)**

Define the maximum amount of RAM allocated to each job.

The number of jobs that can be executed simultaneously depends on the memory limit per job and the total RAM available on the machine. For example, on a machine with 64 GB of RAM, a memory limit of 16 000 MB per job allows a maximum of four jobs to run simultaneously, provided that sufficient CPU cores are available. The remaining jobs are executed in subsequent batches.

### Modal selection

**10 & 11 — Number of rail and sleeper interface modes**

Define the number of interface modes used to represent the coupling between adjacent macro-elements at the rail interfaces and between the two halves of the track at the sleeper interface. The default value is 10 modes per interface.

**12 — Ratio of modes selected with mass filter**

Two criteria are used to select the eigenmodes retained for the harmonic response calculation:

- **Effective mass:** modes are selected according to their effective mass;
- **Modal contribution:** modes are selected according to their contribution to the structural response at a reference contact position, depending on the excitation direction.

The ratio defines the fraction of modes selected using the effective mass criterion. The remaining modes are selected using the modal contribution criterion. The default value is 0.5.

**13 — Number of mode used for phase II**

Define the number of eigenmodes retained from the modal basis calculated in Phase I. The default value is 500.

The required number of eigenmodes and interface modes can be determined through a convergence study by progressively increasing their number and comparing the resulting frequency responses.
