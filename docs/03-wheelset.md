# 3. Wheelset FE

## 3.1 Overview

The Wheelset Finite Element (FE) module simulates the dynamics of a 3D railway wheelset. The harmonic response of the wheelset is calculated for a **unit force** applied at the wheel/rail contact in **vertical and lateral directions** separately. The main outputs are:

- **Driving-point FRFs** at the wheel–rail contact, used to calculate the wheel–rail interaction;
- **Vibration field over the wheel surface**, used to calculate the acoustic radiation with the Boundary Element Method.

### Assumptions

- The wheelset is modelled under **free boundary conditions**.
- The **rotation of the wheels is not taken into account**.

The calculation is carried out in two main steps:

1. calculation or reuse of the wheelset vibration modes;
2. calculation of the harmonic response of the wheelset using modal superposition.

The graphical interface is divided into three tabs:

- **General**
- **Modes and properties**
- **Execution**

## 3.2 General

The **General** tab defines the simulation name, the output location, and whether the wheelset modes are calculated or reused from a previous simulation.

![Wheelset FE — General tab](images/05-01-wheelset-general.png)

**1 — Simulation name**  

Enter a name for the simulation. The name must not contain spaces or path separators (`/` or `\`).

The results are stored in a folder with this name inside the selected output folder.

**2 — Output folder**  

Select the folder where the simulation results will be stored.

**3 — Write MED**  

Select **Write MED** to additionally export the wheel response as MED files to visualize the wheelset surface vibration (can be read with ParaView for example).

**4 — Compute modes**  

If **Compute modes** is selected, the wheelset modes are calculated.

**5 — Existing modes folder**  
If **Compute modes** is not selected, select an existing `Modes` folder. This allows previously calculated modes to be reused without repeating the modal calculation.

## 3.3 Modes and properties

The **Modes and properties** tab defines the wheelset geometry, material properties and the settings used for the frequency response.

![Wheelset FE — Modes and properties tab](images/05-02-wheelset-modes.png)

**1 — Wheel geometry**  
Two predefined railway passenger wheels are available. Their geometries are shown below.

<p align="center">
  <img src="images/05-03-wheelset-geometry-small.png" alt="Wheelset 1 (small)" width="48%">
  <img src="images/05-04-wheelset-geometry-large.png" alt="Wheelset 2 (large)" width="48%">
</p>

<p align="center">
  <b>Wheelset 1 (small) - diameter 750 mm, left; Wheelset 2 (large) - diameter 920 mm, right.</b>
</p>

The reference coordinate system used in the FE models is:

- **X**: longitudinal direction (direction of travel);
- **Y**: vertical/radial direction;
- **Z**: lateral/axial direction.

Select **Custom** to use your own wheelset model. For a custom wheelset, select the FE wheel mesh and the corresponding projection mesh.

If an existing `Modes` folder is used, the wheel geometry and material properties are taken from the previous modal calculation and cannot be changed.

> [!NOTE]
> Using a **Custom** wheelset is an advanced option. Contact the developers for further information on how to prepare and configure a custom model.

**2 — Export displacement field for BEM**  
Select this option to export the vibration response over the wheel surface for the subsequent Boundary Elements calculation. If it is not selected, only the driving-point FRFs at the selected contact positions are calculated.

The structural response is calculated for the full wheelset. To compute the acoustic radiation, the resulting vibration field on the wheelset surface is extracted and projected on a **single wheel** only. The **projection mesh** is provided automatically for each predefined wheelset.

<p align="center">
  <img src="images/05-05-wheelset-projection-mesh-small.png" alt="Wheelset 1 (small)" width="48%">
  <img src="images/05-06-wheelset-projection-mesh-large.png" alt="Wheelset 2 (large)" width="48%">
</p>

<p align="center">
  <b>Projection meshes: Wheelset 1 (small), left; Wheelset 2 (large), right.</b>
</p>

**3 — FRF type**  
Select whether the frequency response is calculated as **Displacement**, **Velocity** or **Acceleration**.

**4 — Material properties**  
Define the density, Young's modulus and Poisson's ratio of the wheelset material. These properties are used when calculating the wheelset modes.

**5 — Damping**  
Two damping options are available:

- **Nominal**: the damping ratio is assigned according to the number of nodal diameters of the mode. The values are adopted from **[1]**.
- **Constant**: the value specified under **Zeta** is applied to all modes.

**6 — Force position**  
The different force positions are provided to account for variations in the lateral position of the wheel–rail contact as the train moves along the track. Select one or more wheel–rail contact positions on the wheel tread:

- **Nominal**: reference contact position, located **7 cm from the back face rim of the wheel**;
- **Offset-in**: located **1 cm inwards** from the nominal position (**towards the inner side of the wheelset**);
- **Offset-out**: located **1 cm outwards** from the nominal position (**towards the outer side of the wheelset**).

A separate simulation is added to the queue for each selected force position.

**7 — Frequency range**  
Set the minimum and maximum frequencies of the calculated frequency response. The modal basis is calculated to **1.5 times the maximum frequency** including the rigid-body modes.

## 3.4 Execution

![Wheelset FE — Execution tab](images/05-03-wheelset-execution.png)

**1 — Simulation queue**  
Shows the simulations added to the queue, the corresponding contact position and their current status.

**2 — Add to queue**  
Add the defined simulation to the queue. One simulation is added for each selected force position.

**3 — Start queue**  
Run the queued simulations sequentially. The status of each simulation changes from `Queued` to `Running` and then to `Done` or `Failed`.

**4 — Remove selected**  
Remove the selected simulations from the queue.

When **Compute modes** is selected, the modal basis is calculated for the first contact position and reused for the remaining contact positions.

## 3.5 Results

For a simulation called `wheels_structural`, one folder is created for each selected wheel–rail contact position. The responses to the vertical and lateral unit forces are stored separately.

The main result files are organised as follows:

```text
wheels_structural/
├── Modes/                            # Modal basis of the wheelset
└── <contact_position>/
    ├── parameters.json               # Parameters of the simulation
    ├── nodeCoordinates_FE.txt        # Node coordinates and connectivity of the wheelset FE mesh
    ├── nodeCoordinates.txt           # Node coordinates and connectivity of the wheel BE projection mesh
    └── <direction>/
        ├── parameters.json
        └── Outputs/
            ├── FRFcontact_<dir>.txt   # Real and imaginary parts of the driving-point FRFs
            ├── nodeCoordinates_FE.txt
            ├── nodeCoordinates.txt
            ├── FRF_<dir>.txt          # ibration field projected onto the wheel BE projection mesh
            └── FRF_<dir>.med          # Projected vibration field for visualisation
```

where:
- `<contact_position>` corresponds to `nominal`, `offsetIN` or `offsetOUT`;
- `<direction>` corresponds to `vertical` or `lateral`;
- `<dir>` corresponds to `vert` or `lat`, respectively.

The `Modes` folder is generated when *Compute modes* is selected. It contains the modal basis used for the harmonic response calculations and can be reused for subsequent simulations.

The files `nodeCoordinates.txt` and `FRF_<dir>.txt` in the `Outputs` folder are generated when *Export displacement field for BEM* is selected and are used as input for the Boundary Elements calculation. The exported vibration field depends on the selected *FRF type*.

If *Write MED* is selected in addition to *Export displacement field for BEM*, the projected vibration fields are also exported as `FRF_<dir>.med`. These files contain only the real part of the calculated vibration fields and can be opened in Salome or ParaView.

## References

[1] D. J. Thompson. Railway Noise and Vibration: Mechanisms, Modelling and Means of Control. Elsevier,
Oxford, UK, 1st edition, 2009.
