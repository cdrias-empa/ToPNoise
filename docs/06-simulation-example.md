<img src="images/06-track-modes.png" align="right" width="60%">

## Modes definition

- Select *Compute eigenmodes* and fill in the values as in the screen shot. 
- We will run a harmonic simulation of the track for up to **5700 Hz**. For this we need sufficient modes and therefore set the largest frequency for up to which the modal bases are calculated to **12000 Hz** (roughly **2x the maxium frequency**).
- The machine on which this simulation is running has a Processor with **16 cores**. In the modal phase (*Phase I*) two modal bases are calculated simultaneously. For optimal calculation times we recommend setting *Number of cores* equal to **half** the number of available cores (in our case 8 cores). 

<br clear="all">

## Execution parameters

<img src="images/06-track-harmonic-parameters.png" align="right" width="70%">

- Give a name to your simulation and browse to the folder where you want to save your results in.

> [!NOTE]
- During the first installation of ToPNoise you were asked to browse and select a folder that you want to share with the GUI. This folder can be found in `/mnt/shared`.
