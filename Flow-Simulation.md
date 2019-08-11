# pHacktory - Saturn Wheel - Flow Simulation

Opening the folder `01-Sim` will have the different case studies organized within their own respective folders.
```
01-Sim
--> sphereHalf
--> sphereQuad
--> default
--> config1a
--> config1b
```

`sphereHalf` and `sphereQuad` are test cases when trying to figure out if the flow simulation is working with the specified parameters, without the sacrifice of waiting lengthy periods for a conversion in the solution to come.

Then there are the case studies using the entire 3D model within the flow simulation.
* [default](https://github.com/phacktory/saturnWheel/blob/master/01-Sim/default/default.png) - all external structure is extended open
* [config1a](https://github.com/phacktory/saturnWheel/blob/master/01-Sim/config1a/config1a.png) - one of the bottom structures is retracted; the rest is extended open
* [config1b](https://github.com/phacktory/saturnWheel/blob/master/01-Sim/config1b/config1b.png) - two adjacent bottom structures are retracted; the rest is extended open

Refer to the [3D model](https://github.com/phacktory/saturnWheel/wiki/3D-Model) for better clarification

## Linux

While deciding on a flow simulation software, [OpenFOAM](https://github.com/phacktory/saturnWheel/wiki/Flow-Simulation#openfoam) seemed to fit the needs of this project. However, the downside is that the software only runs on a Unix based operating system. Fortunately, Microsoft offers a way to obtain native Unix environment on Windows 10 (eg. [Ubuntu](https://www.microsoft.com/en-ca/p/ubuntu/9nblggh4msv6?activetab=pivot%3Aoverviewtab)). Thankfully, this has greatly reduced the clutter of using a virtual machine box to get a Unix environment on a Windows operating system. 

## [OpenFOAM](https://openfoam.org/)

The website has a wonderful guide of installing OpenFOAM, so go check it out. The version used for this project is OpenFOAM 6.

## How to Run a Simulation
For this example, I will be trying to run the simulation for the default configuration.

### First Things First
For Windows users who are using the native Unix environment from Microsoft, make sure that Xming is running in the background so that the Unix OS can communicate with the Windows' display.

Navigate to the folder where the repository is located.
```Unix Assembly
user@device:~$ cd <path-to-repository>/01-Sim/default/
```

Currently in this folder, the final simulation results are stored. You will identify it by the folder name, which is a number that is not 0 (eg. 7600 in the default folder). We want to run the simulation from time 0, otherwise the simulation will pick with the numbers simulated from latest existing time (eg. 7600). To reset to 0,

Run the Allclean script
```Unix Assembly
user@device:/<path-to-repository>/01-Sim/default/$ ./Allclean
```

### Building the Building Blocks
As the title suggests, we will be generating the 3D grid for the simulation to occur in. This is done by using the openFoam script, blockMesh. This 3D grid is defined by the file `/<path-to-repository>/01-Sim/default/system/blockMeshDict`, where the following is defined:
* Orientation of the X-Y-Z axes
* The size of the block space
* How many cells
* Boundary definitions

blockMesh will read the file and if no issues were found, would generate the 3D grid.

Run blockMesh.
```Unix Assembly
user@device:/<path-to-repository>/01-Sim/default/$ blockMesh
```

### Forming the Form
Forming the spacecraft within the simulation requires generating the surfaces of the spacecraft. This is done by using the openFoam script snappyHexMesh. This function uses the newly generated block mesh and the file `/<path-to-repository>/01-Sim/default/edges.vtk`, which defines the edges of the 3D model, to generate the surfaces. The surfaces and its resolution is defined by the file `/<path-to-repository>/01-Sim/default/system/snappyHexMeshDict`

Run snappyHexMesh
```Unix Assembly
user@device:/<path-to-repository>/01-Sim/default/$ snappyHexMesh -overwrite
```

If errors occur while the snappyHexMesh script was running, we can ignore it for now.

### Simulating the Simulation
We can now begin to simulate. This is done by running the openFoam script simpleFoam. We will add the necessary options to monitor the state of the simulation.

Run simpleFoam.
```Unix Assembly
user@device:/<path-to-repository>/01-Sim/default/$ simpleFoam > log &
```

The `> log` option puts all the simpleFoam outputs into a file named "log". And then `&` will run the simulation script in the background. Now wait until the file `/<path-to-repository>/01-Sim/default/postProcessing/residuals/0/residuals.dat` is generated. This file records the residuals from the calculations done for each iteration.

Run foamMonitor.
```Unix Assembly
user@device:/<path-to-repository>/01-Sim/default/$ foamMonitor -l postProcessing/residuals/0/residuals.dat
```

This will launch a window that will plot the residuals vs time on a logarithmic graph (hence the `-l` option). We will wait until all the residuals either decrease pass the threshold set in the file `/<path-to-repository>/01-Sim/default/system/controlDict`, or until the residuals remain constant-ish (ie. horizontal line) like the graph below.

![Residuals vs Time Graph](https://github.com/phacktory/saturnWheel/blob/master/01-Sim/default/log_photo.jpg)

To stop the simulation, exit the foamMonitor windows and stop executing the foreground program by pressing `Ctrl+C` in the command line. Bring the simpleFoam job to the foreground by running:

```Unix Assembly
user@device:/<path-to-repository>/01-Sim/default/$ fg
```

Stop executing the foreground program by pressing `Ctrl+C` in the command line.

### Reap the Results
Let us view the final results. Start paraFoam, the tool that allows you to visualize the simulation results.

```Unix Assembly
user@device:/<path-to-repository>/01-Sim/default/$ parafoam
```