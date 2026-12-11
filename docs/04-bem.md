# 4. Boundary Element Method (BEM)

## 4.1 Overview

The Boundary Element Method (BEM) module calculates the acoustic radiation of the **rail, sleepers and wheel**. It uses the vibration fields calculated with the *Track* and *Wheelset FE* modules to obtain the vibro-acoustic transfer functions of each component for **vertical** and **lateral unit forces**.

The main outputs **per component** are:

- **Acoustic pressure per unit force** at the defined receiver positions **[Pa/N]**;
- **Radiated sound power per squared unit force** **[W/N²]**;
- **Radiation efficiency**;
- **Boundary solution** on the vibrating surface (**boundary normal velocity** and **boundary pressure**), which can be reused to calculate the acoustic pressure at different receiver positions without repeating the BE solution.

### Assumptions

- The acoustic radiation is calculated in **free field**. Propagation effects from the ground and ballast are not taken into account.
- Only a **single rail** and a **single wheel** are considered.

The calculated structural vibration field from the FE models is first projected onto the BE surface mesh (**linear triangular surface elements**). The **surface normal velocity field** is then used as **boundary condition** for the acoustic calculation. The simulation is therefore carried out in two main steps:

1. Solve the boundary element probelm to calculate the **pressure field on the boundary** of the vibrating component;
2. From the **boundary solution** calculate the pressure field at the given receiver positions.

If an existing boundary solution is used, only the second step is repeated.

The graphical interface is divided into four tabs:

- **General**
- **Track**
- **Wheel**
- **Execution**

## 4.2 General

The **General** tab defines the output location, receiver positions, computational backend and force directions used for the acoustic calculations.

![BEM — General tab](images/06-01-bem-general.png)

**1 — Output folder**  

Select the folder where the results will be stored.

**2 — Receiver position**  

Select the receiver positions where the pressure field is calculated. Two predefined measurement positions are available:

- **M75**: 7.5 m from the track centreline and 1.2 m above the rail head;
- **M3**: 3 m from the track centreline and 1.2 m above the rail head.

> [!NOTE]
> For both predefined positions, an array of receivers distributed along a line parallel to the track from **−25 m to +25 m**, with a spacing of **0.1 m** is created. These receivers are used later to reconstruct the **single-axle pass-by**.

Select **Custom** to define other receiver positions.

**3 — Custom receiver**  

For custom receivers, select a `.csv` or `.xlsx` file without a header. Each row defines one receiver using three columns:

1. Lateral distance from the track centreline [m];
2. Height above the rail head [m];
3. Longitudinal position relative to the centre of the model [m], which in this case is 0 m.

**4 — Device Interface**  

Select the computational backend used for the BE calculation:

- **Opencl**: recommended for faster computations;
- **Numba**: use this option if there are issues with the drivers.

**5 — Force direction**  

Select the force directions to be considered in the acoustic calculation: **vertical**, **lateral**, or both. The acoustic response is calculated separately for each direction.

> [!NOTE]
> Running both directions is necessary for the full rolling noise prediction workflow.

## 4.3 Track

The **Track** tab defines the input structural response and the BE calculation settings for the **rail and sleepers**.

![BEM — Track tab](images/06-02-bem-track.png)

**1 — Track case name**  

Enter a name for the track simulation. A folder with this name is created in which the results are stored.

**2 — Input displacement field folder**  

Select the folder corresponding to one contact case calculated with the Multi-Sleeper Model.

The rail and sleeper types are read automatically from the structural simulation parameters and their corresponding BE meshes are selected.

The selected folder must correspond to one of the following contact cases:

- `midSpan_nominal`
- `midSpan_offsetIN`
- `midSpan_offsetOUT`
- `quarterSpan_nominal`
- `quarterSpan_offsetIN`
- `quarterSpan_offsetOUT`
- `onSleeper_nominal`
- `onSleeper_offsetIN`
- `onSleeper_offsetOUT`

**3 — Use existing BE results**  

Select this option to reuse an existing boundary solution and calculate the acoustic pressure at different receiver positions without repeating the first step of the BE solution.

Select the folder corresponding to the previously calculated track contact case. The existing boundary solutions of the rail and/or sleepers are then used depending on the components selected for execution.

**4 — BE mesh**  

Select the BE mesh used for the rail and sleepers. Predefined meshes are available for **UIC 60E2**, **UIC 54E2** rail profiles and their corresponding **B91 sleeper** mesh.

When an input displacement field folder is selected, the rail and sleeper types are read from the structural simulation and the corresponding BE meshes are selected automatically.

**5 — Custom BE mesh**  

Select **Custom** to use another rail and/or sleeper BE mesh and specify the corresponding `.msh` file.

> [!NOTE]
> Using a **Custom** mesh is an advanced option. Contact the developers for further information on setting up a new BE mesh.

**6 — Rail height**  

The rail height is used to create the receiver points for the sleepers simulation. It is only needed for *Custom* meshes. For the predefined meshes it is selected automatically.

**7 — Number of substructures**  

The number of substructures determines the total length of the rail and sleepers section included in the acoustic calculation. To simulate the acoustic radiation of a given rail and/or sleeper section, a **substructuring approac**h is used. A **reference substructure mesh** is defined for both the rail and sleepers, as shown below. This reference substructure is **duplicated to the left and right** along the longitudinal direction of the track until the required length is reached.

<p align="center">
  <img src="images/06-03-bem-60E2-mesh.png" alt="UIC 60E2 rail cell (3.6 meters)" width="48%">
  <img src="images/06-04-bem-B91-60E2-mesh.png" alt="B91-60E2 sleepers cell (5 sleepers)" width="48%">
</p>

<p align="center">
  <b>UIC 60E2 rail substructure (3.6 m), left; B91-60E2 sleeper substructure (5 sleepers), right.</b>
</p>

The surface velocity field obtained from the FE models is projected onto each substructure, and the BE problem is solved separately for each one. The total acoustic pressure at the receiver positions is then obtained by **summing the complex pressure fields from all substructures**.

The total number of substructures is defined by the user. For example, for a UIC 60E2 rail profile, a **54 m rail section** can be simulated using **15 substructures**.
The required number of substructures depends on the spatial extent of the structural vibration field obtained from the FE models and on its contribution to the acoustic pressure at the receiver positions. It can be determined through a **convergence study** by progressively increasing the number of substructures and comparing the resulting acoustic pressure spectra. Increasing the number of substructures also increases the computation time.

> [!NOTE]
> The number of substructures must be an **odd number** so that the acoustic model remains symmetric around the reference substructure.

**8 — Number of workers**  

The BE problem is solved separately for each substructure. Dividing the track into substructures overcomes the **memory constraints due to the large scale of a lengthy rail/sleepers section**. It also allows the **parallelization** of the calculations and reduces the overall computation time. The number of substructure simulations running **simultaneously** is controlled by the *number of workers*. Increasing the number of workers reduces the calculation time, provided that sufficient CPU cores are available.

> [!NOTE]
> The number of workers should be selected according to the available computational resources. As a rule of thumb, use at least **3 to 4 CPU cores per worker**. It is also recommended to choose the number of workers as an **integer divisor of the total number of available CPU cores**.

**9 — Zero-velocity groups**  

Specify physical groups of the BE mesh for which the normal surface velocity is set to zero. Multiple group names can be entered separated by commas.

The sleepers are embedded within the ballast and their bottom surface does not radiate. For the predefined sleeper meshes the default group is named `bottom`. It corresponds to the bottom surface of the sleepers, for which the **velocity field is set to zero**.

Leave the field empty if no surface should be excluded from the acoustic radiation.

**10 — Save VTK**  

Select this option to export the projected displacement field on the full mesh of the rail/sleepers section in VTK format for visualization (with ParaView for example).

## 4.4 Wheel

The **Wheel** tab defines the input structural response and the BE calculation settings for the **wheel**.

![BEM — Wheel tab](images/06-03-bem-wheel.png)

**1 — Wheel case name**  

Enter a name for the wheel acoustic simulation. A folder with this name is created in which the BE results are stored.

**2 — Input displacement field folder**  

Select the folder corresponding to one contact position calculated with the Wheelset FE model.

The wheel type is read automatically from the structural simulation parameters and the corresponding predefined BE mesh is selected.

The selected folder must correspond to one of the following contact positions:

- `nominal`
- `offsetIN`
- `offsetOUT`

**3 — Use existing BE results**  

Select this option to reuse an existing BE boundary solution and calculate the acoustic pressure at different receiver positions without repeating the first step of the BE solution.

Select the folder corresponding to the previously calculated wheel contact position. Only the acoustic field at the new receiver positions is recalculated.

**4 — BE mesh**  

Select the BE mesh used for the wheel. Predefined meshes are available for:

- **Wheel 1 (small)**
- **Wheel 2 (large)**

When an input displacement field folder is selected, the wheel type is read from the structural simulation and the corresponding BE mesh is selected automatically.

**5 — Custom BE mesh**  

Select **Custom** to use another wheel BE mesh and specify the corresponding `.msh` file.

> [!NOTE]
> Using a **Custom** BE mesh is an advanced option. Contact the developers for further information on setting up a new mesh.

**6 — Zero-velocity groups**  

Specify physical groups of the BE mesh for which the normal surface velocity is set to zero. Multiple group names can be entered separated by commas.

Leave the field empty if no surface should be excluded from the acoustic radiation.

**7 — Number of workers**  

The BE calculations for the wheel are executed in parallel for different frequencies. The number of frequency calculations performed simultaneously is controlled by the **number of workers**.

Increasing the number of workers can reduce the calculation time, provided that sufficient CPU cores are available.

> [!NOTE]
> It is recommended to use at least **3 to 4 CPU cores per worker** and to choose the number of workers as an **integer divisor of the total number of available CPU cores**.

**8 — Save VTK**  

Select this option to export the interpolated vibration field on the wheel BE mesh in VTK format for visualization (with ParaView for example).

## 4.5 Execution

The **Execution** tab defines the components to be calculated and manages the simulation queue.

![BEM — Execution tab](images/06-04-bem-execution.png)

**1–3 — Components**  

Select the components to be included in the calculation:

- **Wheel**
- **Rail**
- **Sleepers**

One or more components can be selected simultaneously.

**4 — Progress**  

Displays the progress of the simulation queue and reports when a calculation starts, finishes or fails.

**5 — Simulation queue**  

Shows the simulations added to the queue, including the simulation name, component, contact position, force direction and current status.

Each combination of **component** and **force direction** is treated as a separate simulation. For example, selecting the rail and sleepers together with both vertical and lateral directions adds four simulations to the queue.

The simulations in the queue are executed sequentially. The parallelization defined through the **number of workers** is applied internally within each individual simulation.

**6 — Add to queue**  

Add the defined simulations to the queue according to the selected components and force directions.

If a simulation with the same name, component, contact position and force direction is already present in the queue, the user is asked whether it should be replaced.

If results for the same simulation already exist in the output folder, the user is asked whether they can be overwritten.

**7 — Start queue**  

Start the simulations in the queue. The status of each simulation changes from `Queued` to `Running` and then to `Done` or `Failed`.

If a simulation fails, the remaining queued simulations continue to run.

**8 — Remove selected**  

Remove the selected simulation from the queue.

## 4.6 Results

The BE results are stored separately for each component, contact position and force direction.

For track and wheel simulations called `track_acoustic` and `wheel_acoustic`, respectively, the results are organized as follows:

```text
track_acoustic/
└── <contact_position>/
    └── <component_folder>/
        └── <direction>/

wheel_acoustic/
└── <contact_position>/
    └── <direction>/
```

For both track and wheel simulations, the files generated in the `<direction>` folder for a complete BE calculation are:

```text
<direction>/
├── bemData_<component>_<direction>.h5      # BE boundary solution and corresponding BE mesh
├── acouRes_<component>_<direction>.h5      # Acoustic results
├── parameters_<component>_<direction>.json # Parameters used for the calculation
├── <component>_<direction>.vtk             # Interpolated displacement field on the BE mesh
└── log.txt                                 # Calculation log
```

where:
- `<contact_position>` corresponds to one of the nine predefined track contact positions (e.g. `midSpan_nominal` or `onSleeper_offsetOUT`) for the track, and to `nominal`, `offsetIN` or `offsetOUT` for the wheel;
- `<component_folder>` corresponds to `Rail` or `Sleepers`;
- `<component>` corresponds to `rail`, `sleepers` or `wheel`;
- `<direction>` corresponds to `vertical` or `lateral`.

> [!NOTE]
> The VTK files are generated when *Save VTK* is selected and contain both the real and imaginary parts of the interpolated displacement fields. For the rail and sleepers, the normalisation applied during the BE calculation is reversed to recover the original FE displacement scale (mm for a force of 100 kN). For the wheel, the displacement field is exported without additional scaling (m for a unit force).

> [!WARNING]
> **TODO**:Fix this scaling inconsistency

### Boundary solution

The file `bemData_<component>_<direction>.h5` contains the BE boundary solution. Its main datasets are:

| Dataset | Content |
|---|---|
| `frequencies` | Calculated frequencies **[Hz]** |
| `vertices`, `elements` | Node coordinates **[m]** and connectivity of the BE mesh |
| `nodal_displacement` | Structural displacement on the BE mesh nodes (complex) **[m/N]** |
| `normal_velocity` | Normal surface velocity on the BE mesh elements (complex) **[ms⁻¹/N]** |
| `nodal_pressure` | Pressure on the BE mesh nodes (complex) **[Pa/N]** |
| `element_areas` | Areas of mesh elements **[m²]** |
| `domain_indices` | Physical domain indices of the BE mesh elements (when available) |
| `c` | Speed of sound **[m/s]** |
| `rho` | Air density **[kg/m³]** |
| `iterations` | Number of solver iterations per frequency |
| `times` | Calculation time per frequency **[s]** |

For the rail and sleepers, the number of solver iterations and calculation times are stored separately for each substructure and frequency.

This file contains the information required to evaluate the acoustic pressure at other receiver positions without solving the first step of the BE problem again.

### Acoustic results

The file `acouRes_<component>_<direction>.h5` contains:

| Dataset | Content |
|---|---|
| `frequencies` | Calculated frequencies **[Hz]** |
| `receiver_positions` | Absolute Cartesian coordinates of the receiver positions **[m]** |
| `pressure` | Acoustic pressure at each receiver (complex) **[Pa/N]** |
| `power` | Radiated sound power **[W/N²]** |
| `mean_square_velocity` | Spatially averaged mean square velocity **[m²s⁻²/N²]** |
| `radiation_efficiency` | Radiation efficiency |

When *Use existing BE results* is selected, the existing `bemData_<component>_<direction>.h5` and `acouRes_<component>_<direction>.h5` files are used to generate a new acoustic results file for the new receiver positions. Only the acoustic pressure is recalculated. The radiated sound power, mean square velocity and radiation efficiency are retrieved from the existing acoustic results.

> [!NOTE]
> The boundary solution file is not copied into the new results folder. If sound power is to be calculated in the Post-processing module, the corresponding `bemData_<component>_<direction>.h5` file must be copied into that folder.
