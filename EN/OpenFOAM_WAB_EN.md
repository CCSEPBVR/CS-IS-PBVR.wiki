# Visualization Procedure for the OpenFOAM Wind Around Building Sample Code (v3.6.0)
By inserting the FoamToPbvr adapter included with pbvr into OpenFOAM, the OpenFOAM solver can generate visualization particles. This adapter is stored in the following Filter directory and can be used, like the particle sampler, by referencing and linking the particle generation library. The adapter converts the computed physical-value variable arrays to the vtkUnstructuredGrid class using the vtk library and passes them to the particle sampler. The following describes how to run the OpenFOAM wind around building sample code included with PBVR.
```
CS-IS-PBVR/Server/Insitulib/unstruct/Filter
```

## Environment Settings
In this example, the sample code was run on the JAEA supercomputer SGI8600.

[Code version] release_v3.6.0

[Modules] gnu/12.4.0 openmpi/5.0.3

[OpenFOAM] v2206 (ESI version) (preinstalled at ``/home/app/OpenFOAM/OpenFOAM-v2206``)

[Sample code name] wind around building

[vtk] Version 9.2.2 (preinstalled at ``/home/center/viztools/VTK-9.2.2``)

[shell] bash

The module load command is as follows.
```
module purge; module load gnu/12.4.0 openmpi/5.0.3
```

The following libraries are assumed to be installed.
- uWebSockets (installation method: [BuildLinux](./BuildLinux_EN#uwebsockets-required))
- VTK (installation method: [BuildLinux](./BuildLinux_EN#vtk-optional))
- KVS (installation method: [BuildLinux](./BuildLinux_EN#kvs-required))
  - **KVS must be built and installed with `KVS_SUPPORT_EXTENDED_FILE_FORMAT` set to 1 in KVS/kvs.conf.**

The following environment variables are assumed to be set.
```
export KVS_DIR=/Path/To/CS-IS-PBVR/KVS/install
export KVS_UWS_DIR=/Path/To/uWebSockets
export VTK_VERSION=9.x (for example, 9.3 for 9.3.1)
export VTK_INCLUDE_PATH=/Path/To/VTK-9.x.x
export VTK_LIB_PATH=/Path/To/VTK-9.x.x
```

## OpenFOAM Settings
To use the pbvr library in OpenFOAM, align the compilation settings with pbvr.

### Preparing the OpenFOAM Source Code
Because the settings are changed, copy the preinstalled source locally if OpenFOAM is preinstalled, then edit the settings. On SGI8600, copy it with the following commands.
```
mkdir /Path/To/OpenFOAM
rsync -r /home/app/OpenFOAM/OpenFOAM-v2206 /Path/To/OpenFOAM
rsync -r /home/app/OpenFOAM/ThirdParty-v2206 /Path/To/OpenFOAM
```

### Enabling OpenFOAM Commands
Set `WM_COMPILER` in `/Path/To/OpenFOAM/OpenFOAM-v2206/etc/bashrc` to `Gcc`, and set `projectDir` to `/Path/To/OpenFOAM/OpenFOAM-v2206`, as shown by the red lines in the figure below.

 <p align="center">
 <img src="../img/OpenFOAM/OpenFOAM_WAB_2.png" alt="workload" width=40%>
 </p>

Run the following commands.
```
source /Path/To/OpenFOAM/OpenFOAM-v2206/etc/bashrc # Enable OpenFOAM commands
cd /Path/To/OpenFOAM/OpenFOAM-v2206
./Allwmake -j$(nproc)                              # Build OpenFOAM
source /Path/To/OpenFOAM/OpenFOAM-v2206/etc/bashrc # Update OpenFOAM commands
icoFOAM --help                                     # Confirm that OpenFOAM commands can be used
```

### OpenFOAM Compilation Settings
In `/Path/To/OpenFOAM/OpenFOAM-v2206/wmake/rules/General/Gcc/c++`, change the `CC` item as shown below.
```
CC          = mpic++$(COMPILER_VERSION) -std=c++14 -m64 -pthread -fopenmp
```
 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_WAB_3.png" alt="workload" width=60%>
 </p>

## Build Method
### Building PBVR
Set `PBVR_MACHINE` in `/Path/To/CS-IS-PBVR/Server/pbvr.conf` to `Makefile_machine_gcc_mpi_omp`, and run the following commands.
```
cd /Path/To/CS-IS-PBVR/Server
make -j$(nproc)
```

### Building the Sample Code
Run the following commands to build the sample code. The binary is generated in `$FOAM_APPBIN`.
```
cd /Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/windAroundBuildings_v2206 # Move to the sample code directory
wclean                                                                        # If necessary
wmake -j$(nproc)
```

## Execution Method
The following procedure is assumed.
1. Run the sample code
2. Run the daemon
3. Port forwarding
4. Start and connect the client

### Running the Sample Code
Run the following commands.
```
cd /Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/windAroundBuildings_v2206
mkdir particle_out
```

Set the environment variables as follows. `VIS_PARAM_DIR` is the environment variable used to reference particle parameters. `PARTICLE_DIR` is the environment variable used to store particle data.
```
export VIS_PARAM_DIR=/Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/windAroundBuildings_v2206
export PARTICLE_DIR=/Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/windAroundBuildings_v2206/particle_out
```

Run the following commands.
```
./Allrun.pre # Preprocessing
decomposePar # Domain decomposition
```

Run the sample code with the following command.
```
mpirun -n 2 simpleFoam -parallel
```

### Running the Daemon
Open a new tab, connect to the supercomputer, and run the following commands.
```
module purge; module load gnu/12.4.0 openmpi/5.0.3
cd /Path/To/CS-IS-PBVR/Server
export VIS_PARAM_DIR=/Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/windAroundBuildings_v2206
export PARTICLE_DIR=/Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/windAroundBuildings_v2206/particle_out
./pbvr_server [port number] # The port number is optional. The default is 60000.
```

If the log "waiting connection..." appears, startup succeeded. The server is waiting for a connection, so proceed to the client-side connection operation without stopping it.

### Port Forwarding and Client Execution
For port forwarding to a remote server, client execution, and connection methods, see [Tutorial](Tutorial_EN#example-of-connecting-to-an-interactive-node-through-a-login-node-pbs-environment).

## Visualization Results of the Sample Code
The visualization result of the sample code is shown below. The visualization parameters used at this time are listed below.

 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_WAB_5.png" alt="workload" width=80%>
 </p>

* Time step: 400 (steady state)

Transfer function
* Color Function Synthesizer : C1
* Opacity Function Synthesizer : O1
* Color Map Function [C1] : $dq1x * dq2y + dq2y * dq3z + dq3z * dq1x - dq1y * dq2x - dq2z * dq3y - dq3x * dq1z$
* Opacity Map Function[O1] : $dq1x * dq2y + dq2y * dq3z + dq3z * dq1x - dq1y * dq2x - dq2z * dq3y - dq3x * dq1z$
* minmax mode: User defined Min Max

Glyph
* scale factor : 15
* Distribution mode: Uniform Distribution
* Size: constant
* Color : Variables Array
  * Number of variables: 3
    * q1
    * q2
    * q3

plot over line
* Resolution:256
* Target: q1
* Start point: (-20, 160, 50)
* End point: (350, 160, 50)

## About the Sample Code

### Calculation Details

This sample code calculates a three-dimensional wind around building simulation. Wind flows in from the x direction, from the front boundary surface.

The calculation parameters are as follows. Particles show the Q value, glyphs show the wind velocity magnitude, and plot over line shows the x-component distribution of wind velocity.
* MPI parallel count: 2MPI (to change the parallel count, see [below](#how-to-change-the-mpi-parallel-count))
* Inflow velocity (m/s): 10
* Number of cells: 185,237
* Cell types: hexahedra, pyramid, polyhedron
* Calculation domain (L_x, L_y, L_z): (350, 280, 140)
* Reynolds number (kinematic viscosity): 2.33e8 (0.00001)

### Include Files

 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_WAB_6.png" alt="workload" width=40%>
 </p>

The figure above is only an example, and the required files vary depending on the solver.

### PBVR Function Integration and Output Interval Control in simpleFoam.C

This section explains an example of PBVR function integration and output interval control in simpleFoam.C.

Like OpenFOAM, the adapter uses a method of inserting include files. As shown in the figure, PBVR functions are called by expanding the specified filter file (red line). Details are described later.

 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_WAB_7.png" alt="workload" width=40%>
 </p>

There are two types of adapters: polyhedron type and mixed element type. However, this sample code can use only the polyhedron type.

| Supported type | File name |
|----------------|-----------|
| Polyhedron type | Conversion_from_OpenFOAM_to_vtkpolyhedron_***.h |

The adapter uses the `.h` file with (**initial_step**) the first time it is used, and the `.h` file with (**later_step**) from the second time onward.

## About the FoamToPbvr Adapter

This section explains the FoamToPbvr adapter, which repacks information from OpenFOAM format to VTK format.
This adapter uses vtk library functions to convert OpenFOAM-format coordinates, connectivity information, and variable data to the vtk format supported by the particle sampler.
Variable data is converted at every output step, while coordinate and connectivity data are converted only at the first output step to reduce processing cost.
During conversion, cell data is also converted to point data.

### How to Change the MPI Parallel Count

This section explains how to change the MPI parallel count of the sample code.
To change the MPI parallel count to N, preprocessing must be redone. Change the value of ``numberOfSubdomains`` in ``system/decomposeParDict`` to N, and set the values of simpleCoeffs so that ``N = x*y*z`` as shown below.

After making the change, rerun Allrun.pre.
At this time, delete the preprocessing log files (log....).

```
  1 /*--------------------------------*- C++ -*----------------------------------*\
  2 | =========                 |                                                 |
  3 | \\      /  F ield         | OpenFOAM: The Open Source CFD Toolbox           |
  4 |  \\    /   O peration     | Version:  v2206                                 |
  5 |   \\  /    A nd           | Website:  www.openfoam.com                      |
  6 |    \\/     M anipulation  |                                                 |
  7 \*---------------------------------------------------------------------------*/
  8 FoamFile
  9 {
 10     version     2.0;
 11     format      ascii;
 12     class       dictionary;
 13     object      decomposeParDict;
 14 }
 15 // * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * //
 16
 17 numberOfSubdomains N;   <-- This number
 18
 19 method          simple;
 20
 21 simpleCoeffs
 22 {
 23   n ( x y z );  <-- Set these three numbers so their product equals N
 24   delta 0.001;
 25 }
 26
```

Then run the sample code with parallel count N.

```
mpirun -n N simpleFoam -parallel
```

### Steps to Increase Variables for Visualization

To change or add calculation parameters to visualize, edit the adapter.

The adapter is stored in the `/Path/To/CS-IS-PBVR/Server/Insitulib/unstruct/Filter` directory.

To add variables, copy and paste the black-framed section in the figure below and insert the target variable array into InsertNextValue(). Be careful not to duplicate variable names.

 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_8.png" alt="workload" width=40%>
 </p>
