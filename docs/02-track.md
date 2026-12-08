# 2. Multi-Sleeper Model

## 2.1 Overview

The Multi-Sleeper Model is a 3D Finite Element (FE) model of a railway track. The model uses frequency-dependent dynamic substructuring to calculate the vibration response of a track with an arbitrary number of sleepers. The track module is based on the Multi-Sleeper model from the [RailTrackModellingToolbox](https://github.com/jcugnoni-heig/RailTrackModellingToolbox). The model was adapted to fit within the ToPNoise rolling noise prediction workflow.

The track module offers two modes of calculation:

- **Predefined inputs:** intended for rolling noise prediction. In this case, the harmonic response of the track is calculated for **vertical and lateral unit forces** applied separately at **predefined contact positions** on the rail. The results are structured for use in the [Boundary Element (BE)](04-bem.md) and [Post-processing](05-postprocessing.md) modules.
- **Custom inputs:** intended for independent investigations of the track dynamics. The user defines the excitation position and direction, as well as the locations at which the Frequency Response Functions (FRFs) are extracted. Since this documentation focuses on rolling noise prediction, please refer to the [RailTrackModellingToolbox](https://github.com/jcugnoni-heig/RailTrackModellingToolbox) repository for further details on this mode of execution.

The structural response of the track is calculated in two main steps:

1. calculation or reuse of the vibration modes of the macro-element (*Phase I*);
2. assembly of the complete track using dynamic substructuring and calculation of its harmonic response (*Phase II*).

The main outputs for the rolling noise prediction workflow are:

- **Direct and cross FRFs** at the wheel–rail contact, used to calculate the wheel–rail interaction;
- **Displacement fields over the rail and sleeper surfaces**, used to calculate the acoustic radiation with the Boundary Element Method;
- **Track Decay Rates (TDR)** in the vertical and lateral directions.

The graphical interface is divided into four tabs:

- **Modes definition**
- **Execution parameters**
- **Parts and materials**
- **Simulation setup**

## 2.2 Modes definition

The **Modes definition** tab defines the parameters used for the modal calculation of the macro-element (*Phase I*).

![Multi-Sleeper Model — Modes definition tab](images/04-01-track-modes.png)

**1 — Compute eigenmodes**

Select this option to calculate the eigenmodes of the macro-element. A new modal calculation is required if no corresponding modal basis exists for the given track.

**2 — Select folder with existing modes**

If *Compute eigenmodes* is not selected, select the `Modes` folder of a previous simulation. This allows previously calculated modes to be reused without repeating *Phase I*.

In this case, the track geometry, material properties and modal calculation parameters are taken from the previous simulation.

**3 — Debug mode**

Select this option to keep the terminal windows open after the modal calculation. This keeps the error(s) visible for debugging. 

> [!NOTE]
> The simulation continues only when the terminal windows are closed manually.

**4 — Largest frequency**

Define the maximum frequency up to which the eigenmodes of the macro-element are calculated. This frequency should be sufficiently higher than the maximum frequency of the harmonic response calculation to ensure convergence of the harmonic solution.

> [!NOTE]
> As a general recommendation, use at least **1.5 times the maximum frequency** of the harmonic response calculation.

**5 & 6 — Frequency for freq-dep materials base I and II**

The harmonic simulation uses frequency-dependent material properties for the rail pads, ballast and USPs. However, the modal basis calculation requires constant stiffness. Therefore, to account for the frequency variation, the module computes **two modal bases**, each using material properties taken at a given reference frequency:

- **Base I:** modal basis used for the low-frequency range (default reference frequency: 1000 Hz);
- **Base II:** modal basis used for the high-frequency range (default reference frequency: 3500 Hz).

**7 — CutOff frequency between base I and II**

Define the frequency separating the two ranges. *Base I* is used for frequencies up to and including the cut-off frequency, and *Base II* for frequencies above it. 

> [!NOTE]
> The default values for the modal bases calculation available in the GUI were determined for the track configurations investigated during the validation of the model.

**8 — Number of CPUs**

Define the number of CPUs allocated to the calculation of each modal basis. Since the two modal calculations are executed in parallel, it is recommended not to exceed half the total number of available CPUs.

> [!WARNING]
> **TODO**: Give recommendations on optimal CPUs number for the VM machine.

## 2.3 Execution parameters

The **Execution parameters** tab defines the simulation name, output location, computational resources and modal selection parameters used for the harmonic response calculation (*Phase II*).

![Multi-Sleeper Model — Execution parameters tab](images/04-02-track-execution.png)

### Harmonic simulation parameters

**1 — Simulation name**

Enter a name for the simulation. The name must not contain spaces or path separators (`/` or `\`).

The results are stored in a folder with this name inside the selected output folder.

**2 — Save results to**

Select the folder where the simulation results will be stored.

**3 — Debug mode**

Same as for the modal calculation (see Section 2.2).

**4 — Write MED files**

Select this option to export the structural response as MED files for visualization (with ParaView for example). The number of sleeper sections for which the structural response is exported is defined by the *N° sleeper sections to extract (left/right of loaded sleeper)* parameter in the *Simulation setup* tab (see Section 2.5).

> [!NOTE]
> Saving the MED files increases the computation time and the disk space required to store the results.

**5 — Number of Jobs**

The frequency range of the harmonic response calculation is divided into frequency bands, each corresponding to a separate job. The jobs are calculated in parallel depending on the available computational resources. Increasing the number of jobs generally improves the approximation of the frequency-dependent material properties.

> [!WARNING]
> **TODO**: Explain the approaches used to approximate the frequency-dependent material properties within each frequency band.

**6 — Number of CPUs**

Define the number of CPUs allocated to each job. The number of CPUs allocated to each job must not exceed the number of physical cores.

> [!NOTE]
> The total number of requested CPUs (**Number of Jobs × Number of CPUs**) must not exceed the number of logical CPUs on the machine. However, the number of jobs that can run simultaneously is determined by the number of physical cores and the total RAM.
>
> To check the number of physical cores and logical CPUs on your machine, run `lscpu` in a terminal:
> - **CPU(s):** number of logical CPUs;
> - **Core(s) per socket × Socket(s):** number of physical cores.
>
> For example, on a machine with 10 physical cores and 20 logical CPUs, you can define 5 jobs with 4 CPUs per job. However, only two jobs can run simultaneously, provided that sufficient RAM is available. The remaining jobs are started automatically as the running jobs finish.

> [!WARNING]
> **TODO**: Remove the GUI restriction on Jobs × CPUs. The execution script already supports batching.

**7 — Host server**

Keep the default value `localhost`.

> [!WARNING]
> **TODO**: Remove this field from the GUI.

**8 — Working directory**

Specify the directory where the temporary files required for the calculation are stored. This directory must already exist and have sufficient disk space, as these files can occupy several gigabytes.

> [!WARNING]
> **TODO**: Change the default working directory from `/mnt/results/tmp/` back to `tmp` and give a better estimation of the required storage size for these temporary files.

**9 — Memory limit**

Define the maximum amount of RAM allocated to each job.

The number of jobs that can be executed simultaneously depends on the memory limit per job and the total RAM available on the machine. For example, on a machine with 64 GB of RAM, a memory limit of 16 000 MB per job allows a maximum of four jobs to run simultaneously, provided that sufficient CPU cores are available. The remaining jobs are executed in subsequent batches.

### Modal selection

**10 & 11 — Number of rail and sleeper interface modes**

Define the number of interface modes used to represent the coupling between adjacent macro-elements at the rail interfaces and between the two halves of the track at the sleeper interface.

**12 — Ratio of modes selected with mass filter**

Two criteria are used to select the eigenmodes retained for the harmonic response calculation:

- **Effective mass:** modes are selected according to their effective modal mass;
- **Modal contribution:** modes are selected according to their contribution to the structural response at a reference contact position, depending on the excitation direction.

The ratio defines the fraction of modes selected using the effective mass criterion. The remaining modes are selected using the modal contribution criterion.

**13 — Number of mode used for phase II**

Define the number of eigenmodes retained from the modal basis calculated in *Phase I*.

The required number of eigenmodes and interface modes can be determined through a convergence study by progressively increasing their number and comparing the resulting frequency responses.

> [!NOTE]
> Keeping the default values present in the GUI for the modal selection is recommended. These values, were determined for the track configurations investigated during the validation of the model.

## 2.4 Parts and materials

The **Parts and materials** tab defines the geometry and material properties of the different track components. These parameters cannot be modified when reusing an existing modal basis (see Section 2.2).

### Frequency-dependent material properties

The rail pads, USPs and ballast are modelled using frequency-dependent material properties. These are defined using `.csv` or `.txt` files. Two separate files for **Young's modulus [MPa] and loss factor $\tan\delta$** are required. Each file must contain two columns separated by a space, without a header. The first column corresponds to frequency [Hz] and the second to Young's modulus or $\tan\delta$.

You can provide your own material properties or choose from the files available in the `MaterialsProperties` folder.

### Rails

Two predefined rail profiles are available: **UIC 60E2** and **UIC 54E2**.

Select **Custom** to use your own rail mesh in MED format.

Define the Young's modulus, Poisson's ratio, loss factor and density of the rail.

> [!NOTE]
> - Using a custom FE mesh is an advanced option. Contact the developers for further information on how to prepare and configure custom rail meshes.
> - The rail and sleeper geometries are linked. When using a custom rail profile, a corresponding custom sleeper mesh must also be provided.

### Rail pads

![Multi-Sleeper Model — Rail pads tab](images/04-03-track-railpads.png)

**1 — Material properties**

Select the files containing the frequency-dependent material properties of the rail pad.

Sample material property files for different rail pad types are provided:

| Material | Young's modulus | Damping |
|---|---|---|
| EVA | `E_EVA.csv` | `tanD_EVA.csv` |
| PIB | `E_PIB.csv` | `tanD_PIB.csv` |
| Hard polyurethane | `E_PUhard.csv` | `tanD_PUhard.csv` |
| Soft polyurethane | `E_PUsoft.csv` | `tanD_PUsoft.csv` |
| Damping pad | `E_damped.csv` | `tanD_damped.csv` |

Define Poisson's ratio and density of the rail pad.

**2 — Geometry and mesh**

Two options are available:

- **SingleMat:** predefined rail pad mesh with a thickness of 7 mm;
- **Custom:** user-defined rail pad mesh. Select the corresponding MED file when using a custom rail pad.

Define the thickness of the rail pad. This value can only be modified when using a custom mesh and must correspond to the thickness of the selected mesh.

> [!NOTE]
> - Using a custom FE mesh is an advanced option. Contact the developers for further information on how to prepare and configure custom rail pad meshes.

### Sleepers

![Multi-Sleeper Model — Sleepers tab](images/04-04-track-sleepers.png)

**1 — Material properties**

The sleeper model uses **orthotropic material** properties, with three Young's moduli defined relative to the local directions of the sleeper:

- E1: longitudinal direction;
- E2: vertical direction;
- E3: lateral direction.

Also define Poisson's ratio, loss factor and density of the sleeper.

**2 — Geometry and mesh**

Two predefined meshes of the **B91 concrete sleeper** are available, corresponding to the 60E2 and 54E2 rail profiles. The appropriate mesh is selected automatically according to the rail type.

Select **Custom** to use your own sleeper mesh in MED format.

The **Height** corresponds to the vertical distance between the bottom of the sleeper and the centre of the surface in contact with the rail pad. The default value for the B91 sleeper is 214 mm.

> [!NOTE]
> - Using a custom FE mesh is an advanced option. Contact the developers for further information on how to prepare and configure custom sleeper meshes.

### Clamps

Define the stiffness [kN/mm] and damping [Ns/mm] of the clamps in the three directions:

- **X:** longitudinal direction;
- **Y:** vertical direction;
- **Z:** lateral direction.

> [!NOTE]
> The stiffness and damping values are defined per clamp. Each rail pad is compressed by two clamps, each modelled using two discrete edge elements.

### USPs

![Multi-Sleeper Model — USPs tab](images/04-04-track-USPs.png)

Select **Include USPs** to include under-sleeper pads in the track model.

**1 — Material properties**

Select the files containing the frequency-dependent material properties of the USP

Sample material property files for a USP are provided:

| Material | Young's modulus | Damping |
|---|---|---|
| USP | `E_USP400.csv` | `tanD_USP.csv` |

Define Poisson's ratio and density of the USP

**2 — Geometry and mesh**

One predefined mesh is available (**USP1**), with a thickness of 8.5 mm.

Select **Custom** to use your own USP mesh in MED format. For a custom mesh, specify the corresponding USP thickness.

> [!NOTE]
> - Using a custom FE mesh is an advanced option. Contact the developers for further information on how to prepare and configure custom USP meshes.

### Ballast

![Multi-Sleeper Model — Ballast tab](images/04-04-track-ballast.png)

The ballast is modelled using discrete spring-damper elements. Their stiffness and damping properties are calculated from the material properties and the effective dimensions of the ballast layer.

**1 — Young's modulus and Damping (tanD)**

Select the files containing the frequency-dependent material properties of the ballast.

Sample material property files for the ballast are provided:

| Material | Young's modulus | Damping |
|---|---|---|
| Viscoelastic ballast | `E_bal_viscoelastic.csv` | `tanD_bal_viscoelastic.csv` |

Define the Poisson's ratio of the ballast to calculate its shear modulus.

**2 — Virtual height (m)**

Define the effective height of the ballast layer used to calculate the stiffness of the spring-damper elements.

**3 — Effective area coef (-)**

Define the ratio between the effective loaded area of the ballast underneath the sleeper and the area of the bottom surface of the sleeper.

> [!NOTE]
> The default values  of the ballast virtual height and effective area coefficient were determined for the track configurations investigated during the validation of the model.

## 2.5 Simulation setup

The Simulation setup tab defines the number of sleepers in the track, the frequencies and excitation positions for the harmonic response calculation, and the results to be extracted.

![Multi-Sleeper Model — Rail pads tab](images/04-05-track-setup.png)

### Parameters

**1 — Number of sleepers**

Define the number of sleepers used to represent the track. This value must be an **even integer**.

The default value of 400 sleepers was found sufficient to limit reflections from the track ends for most of the track configurations investigated during the validation of the model. For other track configurations, a convergence study is recommended.

**2 — Sleeper spacing (mm)**

The sleeper spacing is fixed at 600 mm in the current version.

**3 — Rail tilt (-)**

Define the inclination of the rail as a fraction (e.g. 1/40) or a decimal value (e.g. 0.025).

**4 — FRF type**

Select the type of FRFs to be extracted:
- Acceleration [g/N];
- Velocity [m/(N·s)];
- Displacement [mm/N].
  
**5 — Select frequencies**

Define the frequencies at which the harmonic response is calculated. A default list of 350 logarithmically spaced frequencies between 10 and 5700 Hz is given.

The frequencies can be entered manually or copied and pasted from an external table (e.g. Excel).

> [!NOTE]
> The number of frequencies must be at least equal to the Number of Jobs defined in the Execution parameters tab.

### Inputs for BEM

**6 & 7 — Extract rail/sleepers displacement field**

Select these options to extract the displacement field on the surface of the rail and/or sleepers for the BE calculations.

The displacement fields are projected onto predefined surface meshes corresponding to the selected rail and sleeper geometries. For predefined geometries these are selected automatically. For custom meshes, provide the corresponding projection mesh in MED format. 

> [!NOTE]
> Using a custom projection mesh is an advanced option. Contact the developers for further information on how to prepare and configure the projection meshes.

**8 — N° sleeper sections to extract (left/right of loaded sleeper)**

Define the number of sleeper sections on each side of the loaded sleeper for which the displacement fields are extracted.

The default value of 45, corresponds to a total of 91 sleeper sections (including the loaded sleeper) and a track length of 54.6 m.

The maximum value depends on the total number of sleepers in the track model and is equal to **half the number of sleepers minus one**.

This parameter also defines the portion of the track for which the structural response is exported when **Write MED** files is selected.

### Predefined inputs

Select this option when using the track module for **rolling noise prediction**.

**9 — Force position**

The different force positions are provided to account for variations in the lateral position of the wheel–rail contact as the train moves along the track. Nine predefined excitation positions are available. They correspond to combinations of three longitudinal positions within a sleeper span (Mid-span, Quarter-span and On-sleeper) and three lateral positions on the rail head:

- Nominal (at the center of the rail head)
- Offset-in (1 cm offset toward the inner part of the track)
- Offset-out (1 cm offset toward the outer part of the track)

Select one or several excitation positions. For each selected position, two separate harmonic response calculations are executed (vertical and lateral excitation). The corresponding direct and cross FRFs at the excitation position are extracted automatically.

**10 — Compute Track Decay Rate (TDR)**

Select this option to calculate the vertical and lateral TDR. The Mid-span Nominal excitation position is automatically selected when this option is activated, and the FRFs required for the TDR calculation are extracted at predefined positions along the track.

> [!NOTE]
> At least 134 sleepers are required to calculate the TDR. This minimum number is needed for the predefined FRF extraction positions. However, it does not ensure convergence of the harmonic response.

### Custom inputs

Select this option for independent investigations of the track dynamics.

**11 — Force node label**

Define the label of the node group on which the force is applied.

**11 — Vert and Lat**

Define the direction of the excitation force through its vertical and lateral components. These values define only the direction of the force, as the FRFs are **normalized to a unit force**.

**12 — Select FRF node(s)**

Select the node groups at which the FRFs are extracted.

**13 — Select FRF sleeper**

Select the sleeper sections for which the FRFs are extracted.

> [!NOTE]
> If the number of sleepers is modified after selecting the FRF sleepers, the selection must be reviewed and confirmed again.

For further details on the use of custom inputs, please refer to the [RailTrackModellingToolbox](https://github.com/jcugnoni-heig/RailTrackModellingToolbox) repository.

## 2.6 Execution

**14 — List of simulations**

The list on the right-hand side of the GUI contains the simulations to be executed. Select a simulation from the list to display its parameters.

**15 — Manage simulations**

Use the up and down arrows to change the order of execution of the simulations. Use the X button to remove the selected simulation from the list.

**16 — Show mesh**

Select a simulation and click Show mesh to visualize the mesh of the assembled macro-element in Salome.

**17 — Add simulation to list**

Once all the parameters are defined, click Add simulation to list.

When using predefined inputs, a separate entry is added to the list for each selected excitation position. The entries are displayed as `SimulationName/ContactPosition`.

The modal basis is calculated only once (if *Compute eigenmodes* is selected) and reused for the remaining excitation positions.

**18 — Update selected simulation**

Select a simulation from the list, modify its parameters and click Update selected simulation. The modifications apply to all the entries associated with the same simulation name.

**19 — Simulate all**

Click Simulate all to execute the simulations sequentially in the order in which they appear in the list.

> [!NOTE]
> When several simulations share the same modal basis, make sure that the simulation calculating the eigenmodes is executed before those reusing them.

> [!WARNING]
> **TODO**: Verify that for custom inputs a simulation can reuse a modal basis from another simulation in the queue before the latter has been executed.

## 2.7 Results

For a simulation called `track_structural`, one folder is created for each selected wheel–rail contact position. For predefined contact positions, the responses to the vertical and lateral forces are stored separately.

The main result files are organised as follows:

```text
track_structural/
├── Modes/                              # Modal bases of the macro-element 
├── Phase1/                             # Files generated during the calculation of the modal bases
├── TDR.txt                             # Vertical and lateral Track Decay Rates
└── <contact_position>/
    ├── parameters_<direction>.json      # Parameters of the simulation
    └── <direction>/
        ├── parameters.json
        └── Outputs/
            ├── FRF.txt                      # Magnitude and phase of the extracted FRFs
            ├── nodeCoordinates_rail.txt     # Node coordinates and connectivity of the rail BE projection mesh
            ├── nodeDisplacement_rail.txt    # Displacement field projected onto the rail BE projection mesh
            ├── nodeCoordinates_sleepers.txt # Node coordinates and connectivity of the sleeper BE projection mesh
            ├── nodeDisplacement_sleepers.txt # Displacement field projected onto the sleeper BE projection mesh
            ├── meshProj_rail.med            # Rail BE projection mesh
            ├── meshProj_sleepers.med        # Sleeper BE projection mesh
            ├── skeletonProj_rail.med        # Rail FE surface mesh
            ├── skeletonProj_sleepers.med    # Sleeper FE surface mesh
            ├── resuProj_rail.med            # Projected rail displacement field for visualisation
            ├── resuProj_sleepers.med        # Projected sleeper displacement field for visualisation
            ├── skeleton.med                 # FE mesh of the selected portion of the track
            └── resultsHarmonic.med          # Displacement field of the selected portion of the track
```

where:
- `<contact_position>` corresponds to one of the nine predefined track contact positions, for example `midSpan_nominal` or `onSleeper_offsetOUT`;
- `<direction>` corresponds to `vert` or `lat` for predefined inputs, and to `custom` for a user-defined force direction.

> [!NOTE]
> For custom inputs, the folder is named after the selected force node. If this node corresponds to one of the nine predefined contact positions, the folder takes the name of that contact position instead.

The `Modes` and `Phase1` folders are generated when *Compute eigenmodes* is selected.

The node coordinates, projected displacement fields and corresponding MED files are generated when *Extract rail displacement field* and/or *Extract sleepers displacement field* are selected. The node coordinates and displacement field text files are used as input for the Boundary Elements calculation.

If *Write MED* is selected, the displacement field of the portion of the track defined by the *N° sleeper sections to extract (left/right of loaded sleeper)* is exported as `resultsHarmonic.med`. The saved displacement field MED files contain only the real part of the calculated displacement fields and can be opened in Salome or ParaView.

### Track Decay Rate (TDR)

If *Compute Track Decay Rate (TDR)* is selected, the file `TDR.txt` is generated in the `track_structural/` folder after completing both excitation directions for the `midSpan_nominal` contact position.

| Column | Content | Unit |
|---|---|---|
| 1 | Frequency | Hz |
| 2 | Vertical TDR | dB/m |
| 3 | Lateral TDR | dB/m |
