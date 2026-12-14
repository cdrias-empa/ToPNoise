# ToPNoise

ToPNoise (**To**ol for **P**rediction of railway **N**oise) is an open-source framework for predicting railway rolling noise.

It combines Finite Element (FE) models of the track and wheelset, a Boundary Element (BE) model for the acoustic radiation of the vibrating railway components, and a post-processing module for contact forces and rolling noise prediction.

The four modules are accessible through the ToPNoise launcher.

<p align="center">
  <img src=".github/GUI_screenshot_1.png" alt="ToPNoise launcher" width="900">
</p>

## Modules

### 1. Multi-Sleeper Model

The *Multi-Sleeper Model* is a 3D Finite Element (FE) model of a railway track. It calculates the vibration response of a track with an arbitrary number of sleepers.

The model is based on the Multi-Sleeper Model from the [RailTrackModellingToolbox](https://github.com/jcugnoni-heig/RailTrackModellingToolbox) and was adapted to fit within the ToPNoise rolling noise prediction workflow.

### 2. Wheelset FE

The *Wheelset FE* model simulates the dynamics of a 3D railway wheelset using *Code_Aster*. 

### 3. Boundary Element Method (BEM)

The *Boundary Element Method (BEM)* module calculates the acoustic radiation of the rail, sleepers and wheel using [Bempp-cl](https://github.com/bempp/bempp-cl).

The vibration fields calculated with the Multi-Sleeper Model and Wheelset FE modules are used as input data for the BE simulation to obtain the vibro-acoustic transfer functions of each component. 

### 4. Post-processing

The *Post-processing* module combines the structural and acoustic results calculated with the FE and BE modules for rolling noise prediction.

It calculates the wheel–rail contact forces, scales the vibro-acoustic transfer functions accordingly, and applies the combined roughness of the wheel and rail to construct pass-by signals and spectra for single or multiple train axles.

## Installation

ToPNoise has been tested on **Ubuntu 24.04 LTS, on 64-bit PCs (x86_64 / amd64)**. The four ToPNoise modules are distributed as Singularity container images.

Refer to the [Getting started](docs/01-getting-started.md) chapter of the documentation for the system requirements and step-by-step instructions on installing and launching ToPNoise.

## Funding & Acknowledgement

This framework was developed in the context of the "Tool for the prediction of railway noise and vibrations
(ToP-Noise)" project funded by the Swiss Federal Office of Environment and the Swiss Federal Office of Transportation and developed in collaboration with EMPA, HEIG-VD and SBB.
