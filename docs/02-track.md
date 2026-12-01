## 2.1 Overview

The Multi-Sleeper Model is a 3D Finite Elements (FE) model of a railway track. The model uses frequency-dependent dynamic substructuring to calculate the vibration response of a track with an arbitrary number of sleepers. The track module is based on the Multi-Sleeper model from [RailTrackModellingToolbox](https://github.com/jcugnoni-heig/RailTrackModellingToolbox) and was adapted to the ToPNoise rolling noise workflow.

The track module offers two modes of calculation:

- **Predefined inputs:** intended for rolling noise prediction. In this case, the harmonic response of the track is calculated for **vertical and lateral unit forces** applied separately at **predefined contact positions** on the rail. The results are structured for use in the Boundary Elements (BE) and Post-processing modules.
- **Custom inputs:** intended for independent investigations of the track dynamics. The user defines the excitation position and direction, as well as the locations at which the FRFs are extracted. Since this documentation focuses on rolling noise prediction, please refer to the [RailTrackModellingToolbox](https://github.com/jcugnoni-heig/RailTrackModellingToolbox) repository for further details on this mode of execution.

Each macro-element represents one half of the track over one sleeper spacing and includes the rail, rail pad, clamps, half-sleeper, ballast and, optionally, an under-sleeper pad (USP). The complete track consists of 400 sleepers, corresponding to a track length of 240 m for a sleeper spacing of 600 mm. The rail, rail pads, sleepers and USPs are modelled using **3D solid elements**, whereas the ballast and clamps are represented by spring-damper elements.

For structural response of the track is calculated in two main steps:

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
