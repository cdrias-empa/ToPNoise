## 2.1 Overview

The Multi-Sleeper Model is a 3D Finite Elements (FE) model of a railway track. The model uses frequency-dependent dynamic substructuring to calculate the vibration response of a track with an arbitrary number of sleepers. The track module is based on the Multi-Sleeper model from [RailTrackModellingToolbox](https://github.com/jcugnoni-heig/RailTrackModellingToolbox) and is adapted to the ToPNoise rolling noise workflow.

Each macro-element represents one half of the track over one sleeper spacing and includes the rail, rail pad, clamps, half-sleeper, ballast and, optionally, an under-sleeper pad (USP). The complete track consists of 400 sleepers, corresponding to a track length of 240 m for a sleeper spacing of 600 mm.

The harmonic response of the track is calculated for a **unit force** applied at the wheel/rail contact in **vertical and lateral directions** separately. The main outputs are:

- **Direct and cross FRFs** at the wheel–rail contact, used to calculate the wheel–rail interaction;
- **Vibration fields over the rail and sleeper surfaces**, used to calculate the acoustic radiation with the Boundary Elements Method;
- **Track Decay Rates (TDR)** in the vertical and lateral directions.

### Assumptions

- The track is uniform along its length, with identical track components and constant sleeper spacing.
- The structural response is assumed to be linear.
- The rail, rail pads, sleepers and USPs are modelled using **3D solid elements**, whereas the ballast and clamps are represented by **spring-damper elements**.
- The mass of the ballast is not taken into account.

The calculation is carried out in two main steps:

1. calculation or reuse of the vibration modes of the macro-element (Phase I);
2. assembly of the complete track using dynamic substructuring and calculation of its harmonic response (Phase II).

The graphical interface is divided into four tabs:

- **Modes definition**
- **Execution parameters**
- **Parts and materials**
- **Simulation setup**
