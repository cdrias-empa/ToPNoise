# 1. Multi-Sleeper model

## 1.1. Modes definition

<img src="images/06-track-modes.png" align="right" width="60%">

- Select *Compute eigenmodes* and fill in the values as in the screen shot. 
- We will run a harmonic simulation of the track for up to **5700 Hz**. For this we need sufficient modes and therefore set the largest frequency for up to which the modal bases are calculated to **12000 Hz** (roughly **2x the maxium frequency**).
- The machine on which this simulation is running has a Processor with **16 cores**. In the modal phase (*Phase I*) two modal bases are calculated simultaneously. For optimal calculation times we recommend setting *Number of cores* equal to **half** the number of available cores (in our case 8 cores). 

<br clear="all">

## 1.2. Execution parameters

<img src="images/06-track-harmonic-parameters.png" align="right" width="70%">

- Give a name to your simulation and browse to the folder where you want to save your results in.

> [!NOTE]
> During the installation of ToPNoise you were asked to browse and select a folder that you want to share with the GUI. This folder can be found in `/mnt/shared`.

- Leave *Debug modes* and *Write MED files* unchecked. The latter option saves the displacement field for visualization. Enabling it will slow down the simulation and the resulting files require large storage space depending on the length of the track.
- Select *Number of jobs* and *Number of cores per job* depending on your hardware. The larger the number of jobs the better the **approximation of the frequency-dependent material properties** is. For each job we recommend having **2 to 4 cores**. On our 16 cores machine we use 4 jobs with 4 cores per job.
- The default *Working directory* is set to `/tmp/`. **Temporary** simulation files are saved in this folder and are **deleted** at the end of the simulation. Leave it as it is or insert the path to a folder of your choice. Make sure that such a folder exists (`/tmp/` is in general a default folder inside Linux systems' **root directory**).
- The memory limit defines the maximum memory used per job. Set it based on the number of jobs you selected. We set it to **32 GB** for our machine with **125 GB of RAM**.

## 1.3. Parts and materials

### Rail

<img src="images/06-track-properties-rails.png" align="right" width="50%">

- Select the **60E2** rail profile. The material properties in the screenshot correspond to the values for **steel**.

<br clear="all">

### Rail pads

<img src="images/06-track-properties-rail-pads.png" align="right" width="60%">

- Select Young's modulus and loss factor $\tan\delta$ for the **EVA** rail pads. These are the **stiff** pads commonly used in Switzerland.
- Use the given *Poisson's ratio* and *density* to calculate the **stiffness** of the pads.
- We use the **SingleMat** mesh. It correpsonds to a **160x150 mm²** pad with a **7 mm** thickness.

<br clear="all">

### Sleepers

<img src="images/06-track-properties-sleepers.png" align="right" width="60%">

- We use the **B91 concrete sleeper**, also commonly used in Switzerland. For this sleepers, the **214 mm** height corresponds to the vertical distance between the bottom of the sleeper and the centre of the surface in contact with the rail pad.
- The values given for the material properties are the typical values for **concrete** sleepers.

<br clear="all">

### Clamps

<img src="images/06-track-properties-clamps.png" align="right" width="60%">

- Each rail pad is compressed by two clamps, each modelled using two **discrete edge elements**.
- For our case, we assign stiffness in the **vertical direction only** and we give it a values of **0.75 kN/mm**.

<br clear="all">

> [!NOTE]
> We will not include USPs in this tutorial. Leave it unchecked.

### Ballast

<img src="images/06-track-properties-ballast.png" align="right" width="50%">

- The ballast is modelled using **discrete spring-damper** elements connected to the bottom of the sleepers (or USPs when it is selected). The available material proprties files `E_bal_viscoelastic` and `tanD_bal_viscoelastic` correspond to frequency-dependent Young's modulus and $\tan\delta$ fitted from **measurements**.
- The *Virtual height* is the effective height of the ballast bed. The *Effective area coef* is the ratio between the loaded area of the ballast and the area of the bottom surface of the sleeper. With the given *Poisson's ratio*, they are used to calculate the **effective stiffness** of the ballast.

<br clear="all">

## 1.4. Simulation setup

### Parameters

<img src="images/06-track-setup-parameters.png" align="right" width="45%">

- For the second phase of the simulation (*Phase II*), we need to define the number of sleepers in the track we want to model. For the EVA rail pads that we are using for this tutorial, **400 sleepers** is enough to **avoid reflections** from the ends of the track.
- The *Sleeper spacing* is greyed out. In the current version of the tool, this parameter cannot be modified.
- For the typical Swiss tracks, the rail titl is **1/40**. 
- For the Frequency Response Functions (FRFs), we extract them as **acceleration**. In this case, the resulting FRFs will be **accelerance [g/N]**.
- When you click on the *Select frequencies...* button, a window with a list of frequencies pops up. We will use the default list which corresponds to  **350** logarithmically spaced frequencies between **10 and 5700 Hz**.

### Inputs for BEM

<img src="images/06-track-setup-BEM.png" align="right" width="45%">

- We check both extraction tick boxes so that the displacement field on the surface of the rail and sleepers is saved for later Boundary Element (BE) calculation.
- We set the N° of sleeper sections to extract to **45**. This means that we extract the displacement field on 45 sleepers left and right of the sleeper on which the load is applied. This corresponds to **91 sleepers** (54.6 m track length).

### Predefned inputs - Force position

<img src="images/06-track-setup-predefined-inputs.png" align="right" width="45%">

- Select *Predefined inputs*. The available force positions are given for 3 longitudinal positions within a sleeper span. For each of these positions, 3 positions on the rail head are given: a nominal position and two offsets. Select **Nominal** at **Mid-span**. These are used to account for variations in the lateral position of the wheel–rail contact as the train moves along the track.
- Check the *Compute Track Decay Rate (TDR)* box to calculate the vertical and lateral TDR.

> [!NOTE]
> TDR calculation requires the force to be applied at the mid-span for a nominal position on the rail head.

<br clear="all">

## 1.5. Execution & Outputs

### Running the simulation

<img src="images/06-track-execution.png" align="right" width="60%">

- Once you introduce all the parameters, click on *Add simulation to list*. This will include an item within the simulation queue labeled according to the *Simulation name* that you gave and the *Force position* that you selected.
- Click on *Simulate all* to run the calculations.

> [!NOTE]
> We selected only **one force position**. For this case, the eigenmodes calculation runs first. Once the modal bases are calculated, the harmonic response is calculated for **vertical and lateral unit forces**.
> If **two force positions** were selected for the same track properties, the modes calculation is done **only once** and **reused** for the remaining positions.

<br clear="all">

### Simulation progress

#### Modes calculation

- Once the simulation is executed, **three** terminals pop up.
- The first window (**picture on the left**) corresponds to the **main terminal** where you can follow the **progress** of the simulation. It is also where the **errors** are shown.

<p align="center">
  <img src="images/06-01-track-main-terminal.png" width="49%">
  <img src="images/06-01-track-bases-terminals.png" width="49%">
</p>

- The message `Running eigenmodes simulation: "MODES" ...` is displayed (as in the **screenshot on the left**) when the modal calculation starts.

- The other two terminals (**screenshot on the right**) correspond to the calculation of the **two modal bases**. The two simulations run in **parallel**. These two windows will close once the modal caclulation runs successfully.

<br clear="all">

#### Harmonic simulation

<img src="images/06-01-track-main-terminal-modes-over.png" align="right" width="48%">

- The message `Running eigenmodes simulation: "MODES" over` is shown when the modal calculation runs successfully.
- The harmonic simulation starts when `Running harmonic simulation: "lat" ...` is displayed. The harmonic response is calculated for **lateral unit force first**.
- In addition to the main terminal window, additional **4 terminal windows** pop up as the harmonic simulation starts (**bottom left** screenshot). This is because we chose the value of **4** for the number of jobs.
- The harmonic simulation for **vertical unit force** runs directly after the lateral direction. When both directions are finished `Running harmonic simulation: "vert" over.` is displayed.

<br clear="all">

<p align="center">
  <img src="images/06-01-track-harmonic-terminal.png" width="48%">
  <img src="images/06-01-track-main-terminal-harmonic-over.png" width="48%">
</p>

<br clear="all">

### Simulation outputs

- You will find a folder in the `Ouput folder` that you selected with the name of the simulation that you chose.

<p align="center">
  <img src="images/06-01-track-output-main-folder.png" width="40%">
  <img src="images/06-01-track-output-secondary-folder.png" width="40%">
</p>

<br clear="all">

<img src="images/06-01-track-output-tertiary-folder.png" align="right" width="30%">

- The results folder contains the results for the selected contact position(s) (**top left** screenshot).
- It contains the `Modes` folder which can be re-selected and used for a new harmonic simulation without repeating the modal calculation.
- `Phase 1` folder contains files generated after the modes calculation.
- We selected `Midspan_nominal` as the contact position. If the simulation ran properly, you should see `lat` and `vert` folders inside the corresponding folder (**top right** screenshot). Inside each, and within the `Outputs` folder are the main results (**bottom right** screenshot). Refer to [Section 2.7 – Results](02-track.md#27-results) for the description of each file.
- All the FRFs are stored in `FRF.txt`.
- When *Compute TDR* is selected then the vertical and lateral TDR are saved in `TDR.txt`.
- Now that the track simulation is done we move to the wheelset simulation.   

<br clear="all">

# 2. Wheelset FE

## 2.1. General

<img src="images/06-02-wheelset-general.png" align="right" width="60%">

- In the *General* tab, enter a name for your wheelset simulation and browse to the folder where you want to save your results. A folder with the name that you gave is created within this output folder.
- We are running a simulation from scratch so keep *Compute modes* checked.

## 2.2. Modes and properties

### Geometry and material properties

<img src="images/06-02-wheelset-geometry-material.png" align="right" width="60%">

- Select the small wheels. This correspond to a **passenger** wheelset with a **diameter of 750 mm**.
- We set the *FRF type* to **Accelerance [g/N]**.
- Check the *Export vibration field for BEM* so that the necessary files for the BE calculation are stored.
- The given material properties correspond to **steel**.
- We use **Nominal** damping. These, values are adapted from **[1]**  and they are assigned based on the number of **nodal diameters** of the wheelset modes.

### Contact position and frequency range

<img src="images/06-02-wheelset-force-frequency.png" align="right" width="60%">

- Three positions on the wheel tread are available. We select the **nominal** position located **7 cm** from the back face rim of the wheel.
- Set the frequency range to **10-5700 Hz**.

## 2.3. Execution & Outputs

### Running the simulation

<img src="images/06-02-wheelset-execution.png" align="right" width="60%">

- Once you enter all the parameters click on *Add to queue*. If no error message is shown, an item is added to the queue table.
- The simulation is labeled according to the name you entered  and contact position.
- Click on *Start queue* and track the simulation progress in the *Status* column.

<br clear="all">

### Simulation progress

- When you start the simulation two terminal windows pop up.
- Similar to the track model, the first window (**left screenshot**) is the **main** terminal. It displays the overall **progress** of the simulation. The highlighted parts in the screenshot show the beginning and end of the modes and harmonic simulations.
- The harmonic simulation uses the calculated **modal basis** to calculate the response for **vertical** and **lateral** **unit forces** separately.
- The message `runSingleSimu.py finished` is displayed when the simulation is over.
- The second window (**screenshot on the right**) is an auxilary window that displays the details of the calculation steps. 

<p align="center">
  <img src="images/06-02-wheelset-main-terminal.png" width="48%">
  <img src="images/06-02-wheelset-secondary-terminal.png" width="48%">
</p>

### Simulation outputs








