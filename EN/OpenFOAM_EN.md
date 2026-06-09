# How to Visualize OpenFOAM Output Results
To visualize OpenFOAM calculation results with PBVR, the data must be converted to a file format that PBVR can process, such as VTK, EnSight Gold, or CGNS. Use OpenFOAM functions such as foamToVTK or foamToEnsight for this conversion.<br>
Examples are shown below. For how to enable OpenFOAM commands, see [this section](#how-to-create-sample-data-in-ensight-gold-format).
```
foamToEnsight -no-boundary -time 0:1 # Convert to EnSight Gold format
foamToVTK -no-boundary -time 0:1 # Convert to VTK format
```
The `time` option specifies the time range of the data to convert.
The `no-boundary` option removes outer polygon data and converts only the internal volume data.
PBVR cannot display data that includes outer polygons, so convert only the internal volume data.
Some commands and options may not be available depending on the OpenFOAM version, so check the manual or help command. If a command or option is unavailable, another method is to use the `paraFoam` command to create files for ParaView and then export the desired file format from ParaView.

# Integrating pbvr into OpenFOAM
By inserting the FoamToPbvr adapter included with pbvr into OpenFOAM, the OpenFOAM solver can generate visualization particles. This adapter is stored in the following Filter directory and can be used, like the particle sampler, by referencing and linking the particle generation library. The adapter converts the computed physical-value variable arrays to the vtkUnstructuredGrid class using the vtk library and passes them to the particle sampler. The following describes how to run the OpenFOAM sample code included with PBVR.
```
CS-IS-PBVR/Server/Insitulib/unstruct/Filter
```

## Environment Settings
In this example, the sample code was run on the JAEA supercomputer SGI8600.

[Code version] release_v3.6.0

[Modules] gnu/12.4.0, openmpi/5.0.3

[OpenFOAM] 10 (Foundation version) (preinstalled at ``/home/app/OpenFOAM/OpenFOAM-10``)

[Sample code name] cavity flow

[vtk] Version 9.2.2 (preinstalled at ``/home/center/viztools/VTK-9.2.2``)

[shell] bash

The module load command is as follows.
```
module purge; module load gnu/12.4.0 openmpi/5.0.3
```

The following libraries are assumed to be installed.
- uWebSockets (installation method: [BuildLinux](BuildLinux_EN#uwebsockets-required))
- VTK (installation method: [BuildLinux](BuildLinux_EN#vtk-optional))
- KVS (installation method: [BuildLinux](BuildLinux_EN#kvs-required))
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
rsync -r /home/app/OpenFOAM/OpenFOAM-10 /Path/To/OpenFOAM
rsync -r /home/app/OpenFOAM/ThirdParty-10 /Path/To/OpenFOAM
```

### Enabling OpenFOAM Commands
Set `WM_COMPILER` in `/Path/To/OpenFOAM/OpenFOAM-10/etc/bashrc` to `Gcc`, and set `FOAM_INST_DIR` to `/Path/To/OpenFOAM/OpenFOAM-10`, as shown by the red lines in the figure below.

 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_2.png" alt="workload" width=40%>
 </p>

Run the following commands.
```
source /Path/To/OpenFOAM/OpenFOAM-10/etc/bashrc # Enable OpenFOAM commands
cd /Path/To/OpenFOAM/OpenFOAM-10
./Allwmake -j$(nproc)                           # Build OpenFOAM
source /Path/To/OpenFOAM/OpenFOAM-10/etc/bashrc # Update OpenFOAM commands
icoFOAM --help                                  # Confirm that OpenFOAM commands can be used
```

### OpenFOAM Compilation Settings
In `/Path/To/OpenFOAM/OpenFOAM-10/wmake/rules/linux64Gcc/c++`, change the `CC` item as shown below.
```
CC          = mpic++ -std=c++14 -m64 -fopenmp
```

<p align="center">
<img src="img/OpenFOAM/OpenFOAM_3.png" alt="workload" width=60%>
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
cd /Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/cavity_flow_vtk # Move to the sample code directory
wclean                                                              # If necessary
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
cd /Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/cavity_flow_vtk
mkdir particle_out
```

Set the environment variables as follows. `VIS_PARAM_DIR` is the environment variable used to reference particle parameters. `PARTICLE_DIR` is the environment variable used to store particle data.
```
export VIS_PARAM_DIR=/Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/cavity_flow_vtk
export PARTICLE_DIR=/Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/cavity_flow_vtk/particle_out
```

Run the following commands.
```
./Allrun.pre # Preprocessing
decomposePar # Domain decomposition
```

Run the sample code with the following command.
```
mpirun -n 2 icoFoam -parallel
```

### Running the Daemon
Open a new tab, connect to the supercomputer, and run the following commands.
```
module purge; module load gnu/12.4.0 openmpi/5.0.3
cd /Path/To/CS-IS-PBVR/Server
export VIS_PARAM_DIR=/Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/cavity_flow_vtk
export PARTICLE_DIR=/Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/cavity_flow_vtk/particle_out
./pbvr_server [port number] # The port number is optional. The default is 60000.
```

If the log "waiting connection..." appears, startup succeeded. The server is waiting for a connection, so proceed to the client-side connection operation without stopping it.

### Port Forwarding and Client Execution
For port forwarding to a remote server, client execution, and connection methods, see [Tutorial](Tutorial_EN#example-of-connecting-to-an-interactive-node-through-a-login-node-pbs-environment).

## Visualization Results of the Sample Code
The visualization result of the sample code is shown below. The visualization parameters used at this time are listed below.

 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_5.png" alt="workload" width=80%>
 </p>

* Time step: 300 (steady state)

Transfer function
* Color Function Synthesizer : C1
* Opacity Function Synthesizer : O1
* Color Map Function [C1] : f(q1)
* Opacity Map Function[O1] : f(q1)
* minmax mode: server size Min Max

Glyph
* scale factor : 0.1
* Distribution mode: AllPoints
* Size: constant
* Color : Variables Array
  * Number of variables: 3
    * q1
    * q2
    * q3

plot over line
* Resolution:256
* Target: q1
* Start point: (0.5, 0, 0.05)
* End point: (0.5, 1, 0.05)

## About the Sample Code

### Calculation Details

This sample code calculates two-dimensional cavity flow. A periodic boundary condition is applied in the z direction, making it uniform.

The calculation parameters are as follows.
* MPI parallel count: 2MPI
* Top wall velocity (m/s): 1
* Number of cells (n_x, n_y, n_z): 400 (20, 20, 1)
* Cell type: hexahedra
* Calculation domain (L_x, L_y, L_z): (1, 1, 0.5)
* Reynolds number (kinematic viscosity): 100

### Include Files

 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_6.png" alt="workload" width=40%>
 </p>

The figure above is only an example, and the required files vary depending on the solver.

### PBVR Function Integration and Output Interval Control in icoFoam.C

This section explains an example of PBVR function integration and output interval control in icoFoam.C.

Like OpenFOAM, the adapter uses a method of inserting include files. As shown in the figure, PBVR functions are called by expanding the specified filter file (red line). Details are described later.

 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_7.png" alt="workload" width=40%>
 </p>

There are two types of adapters: polyhedron type and mixed element type. The mixed element type can visualize only HEX, WEDGE, PRISM, and PYR cells included in OpenFOAM's cellModel Class, but it is faster. The polyhedron type can handle cells as they are and therefore supports a wider range.

There is no difference in how to use them, as described later, but using both types together can cause errors, so use only one type.

| Supported type    | File name |
|-------------------|-----------|
| Mixed element type | Conversion_from_OpenFOAM_to_vtk_***.h |
| Polyhedron type    | Conversion_from_OpenFOAM_to_vtkpolyhedron_***.h |

The adapter uses the `.h` file with (**initial_step**) the first time it is used, and the `.h` file with (**later_step**) from the second time onward.

## About the FoamToPbvr Adapter

This section explains the FoamToPbvr adapter, which repacks information from OpenFOAM format to VTK format.
This adapter uses vtk library functions to convert OpenFOAM-format coordinates, connectivity information, and variable data to the vtk format supported by the particle sampler.
Variable data is converted at every output step, while coordinate and connectivity data are converted only at the first output step to reduce processing cost.
During conversion, cell data is also converted to point data.

### Steps to Increase Variables for Visualization

To change or add calculation parameters to visualize, edit the adapter.

The adapter is stored in the `/Path/To/CS-IS-PBVR/Server/Insitulib/unstruct/Filter` directory.

To add variables, copy and paste the black-framed section in the figure below and insert the target variable array into InsertNextValue(). Be careful not to duplicate variable names.

 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_8.png" alt="workload" width=40%>
 </p>

## How to Create Sample Data in Ensight Gold Format
The OpenFOAM tutorial "depthCharge3D" simulation results are used as sample data in Ensight Gold format for CS-PBVR.<br>
This section explains how to run the simulation and output the data.

### Environment Settings
This tutorial was run on the JAEA supercomputer SGI8600.<br>
When running on another server, replace modules and other settings as needed.<br>
[Modules] gnu/9.5.0 openmpi/4.1.4<br>
[OpenFOAM] v2206 (ESI version) (preinstalled at ``/home/app/OpenFOAM/OpenFOAM-v2206``)<br>
[shell] bash<br>
The module load command is as follows.

```
module purge; module load gnu/9.5.0 openmpi/4.1.4
```

### Enabling OpenFOAM Commands
If the OpenFOAM installation directory path is ($install_dir_foam), the copy commands are as follows.

```
cp -r /home/app/OpenFOAM/OpenFOAM-v2206  ($install_dir_foam)
cp -r /home/app/OpenFOAM/ThirdParty-v2206  ($install_dir_foam)
```

Confirm that `WM_COMPILER` in `$(install_dir_foam)`/OpenFOAM-v2206/etc/bashrc is Gcc.
<p align="center">
<img src="img/OpenFOAM/OpenFOAM_10.png" alt="workload" width=60%>
</p>

Set `projectDir` in `$(install_dir_foam)`/OpenFOAM-v2206/etc/bashrc to `$(install_dir_foam)`/OpenFOAM-v2206.
<p align="center">
<img src="img/OpenFOAM/OpenFOAM_9.png" alt="workload" width=60%>
</p>

Enable OpenFOAM commands by executing `bashrc`.

```
source ($install_dir_foam)/OpenFOAM-v2206/etc/bashrc
```

Run `Allwmake` in the OpenFOAM directory.

```
cd OpenFOAM-v2206
./Allwmake
```

Execute `bashrc` again. If the help log appears with the following command, the commands are enabled.

```
source ($install_dir_foam)/OpenFOAM-v2206/etc/bashrc
icoFoam --help
```

### Running the Simulation
Run as follows.
```
# Move to the "depthCharge3D" tutorial directory
cd $(install_dir_foam)/OpenFOAM-v2206/tutorials/multiphase/compressibleInterFoam/laminar/depthCharge3D

# Copy initial conditions
cp -r 0.orig 0

# Generate the mesh
blockMesh
setFields # Divide the calculation domain into subdomains and assign each subdomain
decomposePar # Divide the mesh

# Run the simulation
mpirun -np 4 compressibleInterFoam -parallel > output.log
tail -f output.log # Check the simulation status
```

### Creating Sample Data
Create sample data from the simulation results. Run as follows.<br>
The `time` option specifies the time range of the data to convert.<br>
The `no-boundary` option removes outer polygon data and converts only the internal volume data.

```
reconstructPar -time 0:0.1 # Merge data from all processors
foamToEnsight -no-boundary -time 0:0.1 # Convert to Ensight Gold format
foamToVTK -no-boundary -time 0:0.1 # Convert to VTK format
```
