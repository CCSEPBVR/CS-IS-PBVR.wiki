# Introduction
CS-IS-PBVR is a remote visualization application developed by CCSE@JAEA and is available from [CCSE's Web page](https://ccse.jaea.go.jp/software/).
There are two types of CS-IS-PBVR: one is [CS-PBVR](https://ccse.jaea.go.jp/software/PBVR/), which works in a client-server fashion to visualize data on remote storage.
The other is the In-Situ type [IS-PBVR](https://ccse.jaea.go.jp/software/In-Situ_PBVR/), which visualizes simultaneously with computation on a supercomputer by coupling the visualization code to a large-scale simulation.
In the following, we describe how to build CS-PBVR and IS-PBVR.
A manual describing the build and usage details is available for download, along with the source code.

## CS-PBVR
PBVR provides high-speed remote visualization of large-scale volume data by making use of a visualization library [KVS](https://github.com/CCSEPBVR/KVS). PBVR consists of the following three components.
1. PBVR Filter
PBVR Filter reads volume data and divides it into sub-volumes, each of which becomes the unit to be processed in parallel visualization.
2. PBVR Server 
PBVR Server receives the sub-volumes and applies parallel visualization with PBVR’s particle generation method.
3. PBVR Client
PBVR Client renders the particle data with Open GL using CPU/GPU.

The filter and server programs are implemented in C++ and can be built by switching between a sequential processing version, an OpenMP version for threaded parallel processing, and an MPI+OpenMP version for massively parallel processing. The client program is implemented in C++, Qt5 and OpenGL, and can be built by switching between CPU and GPU renderers using a config file. 

### Build of Filter and Server Program
The filter and the server program are compiled by pbvr.conf and Makefile under the PBVR/ directory in the source code package. pbvr.conf specifies the settings for making and compiling PBVR Filter and PBVR Server.
The parameters in pbvr.conf are used to specify which functions are installed.

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40"><div align="center" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">

parameter | Value | Detail
-- | -- | --
PBVR_MACHINE | String | Compilation setting files under arch/
PBVR_MAKE_CLIENT | 0 or 1 | Support of Open GL ver. PBVR Client
PBVR_MAKE_FILTER | 0 or 1 | Support of PBVR Filter
PBVR_MAKE_SERVER | 0 or 1 | Support of PBVR Server
PBVR_SUPPORT_KMATH | 0 or 1 | Support of KMATH (Server only)
PBVR_SUPPORT_VTK | 0 or 1 | Support of PBVR VTK (Filter only)

</div></html>

For PBVR_MACHINE, specify the compilation setting file in directory arch/ from those listed in the following table.

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40"><div align="center" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">

Filename | Use
-- | --
Makefile_machine_gcc | Serial compilation using gcc
Makefile_machine_gcc_omp | OpenMP compilation using gcc
Makefile_machine_gcc_mpi_omp | MPI+OpenMP compilation using gcc
Makefile_machine_intel | Serial compilation using intel
Makefile_machine_intel_omp | OpenMP compilation using intel
Makefile_machine_intel_mpi_omp | MPI+OpenMP compilation using intel
Makefile_machine_s86_mpi_omp | MPI+OpenMP compilation using JAEA’s supercomputerFor Intel compiler and mpt lib.
Makefile_machine_fugaku_clang | FUGAKU clang mode compilation
Makefile_machine_fugaku_trad | FUGAKU trad mode compilation

</div></html>

On a Linux or Mac system, build the source code and install it as follows.
1. Edit pbvr.conf in directory PBVR/ depending on your environment.
The following example shows the parameters for building OpenMP versions of PBVR Client, PBVR Filter, and PBVR Server using gcc compiler.
```
PBVR_MACHINE=Makefile_machine_gcc_omp
PBVR_MAKE_CLIENT=1
PBVR_MAKE_FILTER=1
PBVR_MAKE_SERVER=1
PBVR_SUPPORT_KMATH=0
```
2. Compile in directory PBVR/ as follows.

$make

Following load modules are generated under PBVR/ directory.
* PBVR Filter:	Filter/pbvr_filter
* PBVR Server:	Server/pbvr_server
* PBVR Client:	Client/pbvr_client

3. Copy the generated load modules to an arbitrary directory that is specified in the PATH environment parameter.

### Build of Client Program
The client program is built using the visualization library [KVS](https://github.com/naohisas/KVS) and the integrated development environment Qt Creator.

As environment variables for installation, specify the KVS installation path in KVS_DIR and add the commands for KVS in PATH. Set the following environment variables from a terminal.
```
export KVS_DIR=~/local/kvs
export PATH=$KVS_DIR/bin:$PATH
```
In addition, for Macs with the M1 chip, it is necessary to switch the architecture. arm64 architecture is used on M1 Macs, but Qt5.12, on which the client program was developed, does not support arm64. On the M1 Mac, please install Rosetta beforehand and switch the architecture to x86-64 by executing the following command in the terminal before the build of KVS.
```
arch -x86_64 bash
```
Set configuration by specifying kvs.conf as following.
```
KVS_ENABLE_OPENGL     = 1
KVS_ENABLE_GLU        = 0
KVS_ENABLE_GLEW       = 0    # Linux/Windowsのみ１とする
KVS_ENABLE_OPENMP     = 0
KVS_ENABLE_DEPRECATED = 0

KVS_SUPPORT_CUDA      = 0
KVS_SUPPORT_GLUT      = 0    # Linux/Windowsのみ１とする
KVS_SUPPORT_OPENCV    = 0
KVS_SUPPORT_QT        = 0
KVS_SUPPORT_PYTHON    = 0
KVS_SUPPORT_EGL       = 0
KVS_SUPPORT_OSMESA    = 0
```
The Mac environment does not use GLUT and GLEW for KVS installation. However, the Linux/Windows environment uses GLUT and GLEW, and you need to install and set the path accordingly.

The client program is conﬁgured in qtpbvr.conf. Edit qtpbvr.conf as follows to enable PBVR_MODE=CS.
```
#PBVR_MODE - Either CS (ClientServer), or IS (Insitu) - Needed on all platforms
PBVR_MODE = CS
#PBVR_MODE = IS
```
Open the project file QtClient.pro included in the source code with Qt Creator to configure and build the client program.

1.	Select “File” -> “Open File or Project”.
2.	Select the QtClient.pro file from the QTPBVR/QtClient directory.
PBVRClient/QtClient/QtClient.pro
3.	Select “QtClient” from Active Project.
4.	Select “Build Settings” and check “Shadow Build”.
5.	Set “../build” in “Build Directory”.

Next, set KVS environment variables in your project. In "Build Settings", press "Detail" in "Build Environment" to expand the section, and the environment variables KVS_DIR (where KVS is installed), KVS_SOURCE (where KVS source code is installed), and GLEW_DIR (where GLEW is installed) is added. 

The project will build default with GPU renderer. The GPU renderer is built by default setting. But CPU renderer can be built for non GPU environment such as supercomputer.
To build the CPU renderer, open pbvr_client -> QtClient -> qtpbvr.conf and change the variable specifying the build mode From "REND_MODE = GPU" to "REND_MODE = CPU".

