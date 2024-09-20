# Building in a Linux environment
The filter program and server program are implemented in C++, and can be built by switching between the sequential processing version, the OpenMP version for thread parallel processing, and the MPI + OpenMP version for massively parallel processing by setting it in the config file.
The client program is implemented in C++, Qt and OpenGL.

## Clone source code
Clone using git command as follows.

```
git clone https://github.com/CCSEPBVR/CS-IS-PBVR.git
cd CS-IS-PBVR
git checkout release/vX.X.X
```

## Building the Filter Server
Among the source code packages cloned to any directory, the CS-IS-PBVR/CS_Server/ directory is compiled by the following pbvr.conf and Makefile. 
Configure make with the pbvr.conf file, build the filter and server program.
The structure of the CS-IS-PBVR/CS_server/ directory is as follows:

```
CS-IS-PBVR
└── CS_server
    ├── Makefile    - Compile the source code under the CS_server
    ├── pbvr.conf   - make configuration file
    ├── pbvr.sln
    ├── pbvr.v12.suo
 ├── Client         - OpenGL version of client program (old client)
 ├── Common         - Protocols, Communications, Common Libraries
 ├── Filter         - Filter program
 ├── FunctionParser - Math Processing Library
 ├── KMATH          - Parallel Random Number Generation Library KMATH
 ├── KVS ※1         - Visualization Library KVS
 ├── Script          
 ├── Server         - Server program
 ├── arch           - Compiler configuration file for each environment
 └── glui           - GUI widget library
```

*1. This KVS is not used in the client program, and this KVS is a proprietary version specialized for parallel visualization processing on the server. 

Specify the function to be installed by changing the input value of the variable in pbvr.conf.  
The list of variables in pbvr.conf is shown below.

| Variables | Input Values | Description |
|---------------------|-------------|-----------------------------------|
| PBVR_MACHINE        | String | Compilation configuration files under arch/ |
| PBVR_MAKE_CLIENT    | 0 or 1      | Whether or not the OpenGL version of the client is supported|
| PBVR_MAKE_FILTER    | 0 or 1      | Is there support for filters? |
| PBVR_MAKE_SERVER    | 0 or 1      | Server Support |
| PBVR_SUPPORT_KMATH  | 0 or 1      | KMATH Support (Server Only) |
| PBVR_SUPPORT_VTK    | 0 or 1      | VTK Support (Filter Only) |

In the variable PBVR_MACHINE, specify the configuration file of MakeFile stored under the arch/ directory according to the compilation environment. 

| File Name | Description |
|----------------------------------|--------------------------------------------------|
| Makefile_machine_gcc             | Configuring Sequential Compilation with gcc |
| Makefile_machine_gcc_omp         | Configuring OpenMP version compilation with gcc |
| Makefile_machine_gcc_mpi_omp     | Configuring MPI+OpenMP Compilation with gcc |
| Makefile_machine_intel           | Configuring Intel Sequential Compilation |
| Makefile_machine_intel_omp       | Configuring OpenMP compilation by intel |
| Makefile_machine_intel_mpi_omp   | Configuring MPI+OpenMP Compilation by Intel |
| Makefile_machine_s86_mpi_omp     | Compile settings on JAEA large computer |
|                                  | Using Intel Compiler and mpt Library |
| Makefile_machine_fugaku_clang    | Configuring Compilation in ARM Clang Mode |
| Makefile_machine_fugaku_trad     | Configuring Compilation in Fugaku (ARM) trad Mode |

Edit pbvr.conf under the 1. CS-IS-PBVR/CS_server/ directory according to the functions to be used in each environment.

    An example of using the gcc compiler to build a filter and server program parallelized by OpenMP is shown below.

    ```
    PBVR_MACHINE=Makefile_machine_gcc_omp 
    PBVR_MAKE_CLIENT=0 
    PBVR_MAKE_FILTER=1 
    PBVR_MAKE_SERVER=1 
    PBVR_SUPPORT_KMATH=0 
    ```

Build under 1. CS-IS-PBVR/CS_server with the following command

    ```
    make -j 16
    ```

    An executable module is created under CS-IS-PBVR/CS_server as shown below.  
    Filter/pbvr_filter  
    Server: Server/pbvr_server

### Filter build for VTK
VTK 6.0 or later is required to build a filter for VTK.
For information on installing the VTK library, refer to the [VTK website](http://www.vtk.org/).
Also, when installing, perform the following settings in CMake-gui. 

1. Turn on the BUILD_SHARED_LIBS option.
1. Set the CMAKE_BUILD_TYPE option to "Release".
1. Set the CMAKE_INSTALL_PREFIX to the location where you want to install VTK.

The settings required for the VTK filter are shown below.

```
export VTK_VERSION=n.n 
export VTK_LIB_PATH=/usr/local/lib 
export VTK_INCLUDE_PATH=/usr/local/include/vtk-n.n 
```

Here, enter the version of VTK to be used in n.n, and rewrite PATH according to the installation environment of the VTK library. 

## Building the Demon Particle Sampler
Among the source code packages cloned to an arbitrary directory, the CS-IS-PBVR/IS_DaemonAndSampler/ directory is compiled by the following pbvr.conf and MakeFile. 
Configure make with the pbvr.conf file and build the daemon and particle sampler.
The structure of the CS-IS-PBVR/IS_DaemonAndSampler/ directory is as follows:

```
CS-IS-PBVR
└── IS_DaemonAndSampler
    ├── pbvr.conf                       - make configuration file
    ├── Makefile                        - Compile the source code under the IS_DaemonAndSampler
 ├── Common                             - Protocols, Communications, Common Libraries
 ├── Daemon                             - Daemon program
 ├── Example                            - Sample test simulation code
 │   ├── C                              - C
 │ │ ├── Hydrogen_AMR                   - Hierarchical Grid Test Program
 │ │ ├── Hydrogen_struct                - Structural Grid Test Program
 │ │ ├── Hydrogen_unstruct              - Unstructured Lattice Test Program
 │ │ ├── Hydrogen_unstruct_prism        - Prismatic Element Unstructured Lattice Test Program
 │ │ ├── Hydrogen_unstruct_pyramid      - Pyramid Element Unstructured Lattice Test Program
 │ │ ├── Hydrogen_unstruct_quadhexa     - Hexahedral Secondary Element Unstructured Lattice Test Program
 │ │ ├── Hydrogen_unstruct_quadtetra    - Tetrahedral Secondary Element Unstructured Lattice Test Program
 │ │ └── Hydrogen_unstruct_tetra        - Tetrahedral Element Unstructured Lattice Test Program
 │ └── Fortran                          - Fortran
 │ ├── Hydrogen_AMR                     - Structural Grid Test Program
 │ ├── Hydrogen_struct                  - Hierarchical Grid Test Program
 │ └── Hydrogen_unstruct                - Unstructured Lattice Test Program
 ├── FunctionParser                     - Math Processing Library
 ├── InSituLib                          - Particle Generation Library
 │ ├── AMR                              - Particle Generation Library for Structural Grids
 │ ├── struct                           - Particle generation library for hierarchical lattices
 │ └── unstruct                         - Particle generation library for unstructured lattices
 ├── KVS                                - Visualization Library KVS
 ├── arch                               - Compiler configuration file for each environment
 └── shell
```

The compiler used for the build is controlled by editing pbvr.conf according to the environment. A list of compilation configuration files that can be used as values of variables is shown below. 

| File Name | Description |
|-------------------------------------|------------------------------------------------------|
| Makefile_machine_gcc                | Configuring Sequential Compilation with gcc |
| Makefile_machine_gcc_omp            | Configuring OpenMP Compilation with gcc |
| Makefile_machine_gcc_mpi_omp        | Configuring MPI+OpenMP Compilation with gcc |
| Makefile_machine_intel              | Configuring Intel Sequential Compilation |
| Makefile_machine_intel_omp          | Configuring intel to compile OpenMP |
| Makefile_machine_intel_mpi_omp      | Configuring intel to compile MPI+OpenMP |
| Makefile_machine_fugaku_clang       | Fugaku (ARM) clang mode compilation settings |
| Makefile_machine_fugaku_trad        | Fugaku (ARM) trad mode compilation settings |
| Makefile_machine_s86_mpi_omp        | Mechanism Compilation settings for SGI8600 (Intel Xeon Gold) |

Edit pbvr.conf under the 1. CS-IS-PBVR/IS_DaemonAndSampler/ directory according to the functions to be used in each environment.

Build under the 1. CS-IS-PBVR/IS_DaemonAndSampler/ directory with the following command.
    ```
    make -j 16
    ```
    
    The following files are generated by make:
    
    | Name                     | Library Name               | Description                                                 |
    |--------------------------|----------------------------|-------------------------------------------------------------|
    | KVS                      | libkvsCore.a               | KVS library. Provides particle data formats and visualization functions. |
    | Common                   | libpbvrCommon.a            | Communication Library. Provides a protocol for socket communication. |
    | Daemon                   | pbvr_daemon                | Daemon for managing processes.                             |
    | FunctionParser           | libpbvrFunc.a              | Formula processing library. Provides mathematical processing functions. |
    | InsituLib/struct         | libInSituPBVR.a            | Particle Generation Library for Structured Grids.          |
    | InsituLib/unstruct       | libInSituPBVR.a            | Particle Generation Library for Unstructured Grids.        |
    | InsituLib/AMR            | libInSituPBVR.a            | Particle Generation Library for Hierarchical Grids.        |


## Building the Client
The client program is built using the visualization library [KVS](https://github.com/naohisas/KVS) and the integrated development environment Qt Creator. 

## Configuring and Building KVS
This client is built using [original version of KVS] (https://github.com/TO0603/KVS), which is an improved version of the original KVS.  
KVS uses OpenGL as the rendering platform.
GLUT is required to display the visualization results in the window.
It is also necessary to install GLEW to reduce the environmental dependency of using OpenGL extensions. 

* Installing GLUT  
    Run the following command from the terminal to install freeglut.
    ```
    sudo apt install freeglut3-dev
    ```
    
* GLEW Installation  
    Run the following command from the terminal to install glew.
    ```
    sudo apt install libglew-dev
    ```

    After installing glut and glew, add the following command to "~/.bashrc".
    ```
    export KVS_GLUT_DIR=/usr/
    export KVS_GLEW_DIR=/usr/
    ```

* KVS library installation  
    Execute the following command from the terminal to clone the KVS library for QTPBVR.
    ```
    git clone https://github.com/TO0603/KVS.git
    cd KVS
    git checkout issueFix/Linux
    ```
    
    Edit KVS/kvs.conf as follows:    
    ```
    #=============================================================================
    #  KVS enable/support flags
    #  $Id: kvs.conf 1525 2013-04-11 02:58:08Z naohisa.sakamoto@gmail.com $
    #=============================================================================
    KVS_ENABLE_OPENGL     = 1
    KVS_ENABLE_GLU        = 1
    KVS_ENABLE_GLEW       = 0
    KVS_ENABLE_OPENMP     = 0
    KVS_ENABLE_DEPRECATED = 0
    
    KVS_SUPPORT_CUDA      = 0
    KVS_SUPPORT_GLUT      = 1
    KVS_SUPPORT_GLFW      = 0
    KVS_SUPPORT_FFMPEG    = 0
    KVS_SUPPORT_OPENCV    = 0
    KVS_SUPPORT_QT        = 1
    KVS_SUPPORT_PYTHON    = 0
    KVS_SUPPORT_MPI       = 0
    KVS_SUPPORT_EGL       = 0
    KVS_SUPPORT_OSMESA    = 0
    ```
    
    After editing, add the following command to "~/.bashrc".    
    ```
    export KVS_DIR=<BASE_DIR>/KVS/install
    ```
    
    After appending, execute the following command to install.
    ```
    source ~/.bashrc
    make -j 16
    ~~Wait for the build to complete~~
    make install
    ```
    
* QTPBVR build  

Open the QTPBVR.pro under the 1. CS-IS-PBVR/QTPBVR/ directory with QtCreator.  
    If "Valid settings not found" is displayed when it opens, click the "OK" button.
    On the project settings screen, check the "Desktop Qt 6.2.4 GCC 64bit" kit and click the "Configure Project" button.
    ![Local Image](img/Build%20for%20Linux/Build%20for%20Linux_1.png "workload")

1. Switch the build setting to Release.
    ![Local Image](img/Build%20for%20Linux/Build%20for%20Linux_2.png "workload")

1. Scroll down and make sure the environment variable KVS_DIR is set.
    ![Local Image](img/Build%20for%20Linux/Build%20for%20Linux_3.png "workload")
    
1. Check the qtpbvr.conf settings from Edit. If you want to load the fbx and .3ds formats PBVR_SUPPORT_FBX set the PBVR_SUPPORT_3DS to 1 and enter the full path of the FBXSDK, Assimp library include, and lib directory.
    ![Local Image](img/Build%20for%20Linux/Build%20for%20Linux_4.png "workload")

1. Right-click on the project and click "Run qmake".
    ![Local Image](img/Build%20for%20Linux/Build%20for%20Linux_5.png "workload")
    
1. After qmake is complete, right-click on the project and click "Build".
    ![Local Image](img/Build%20for%20Linux/Build%20for%20Linux_6.png "workload")
    
1. After the build is completed, make sure that you can execute QTPBVR with the play mark at the bottom left of the screen or Ctrl+R.
    ![Local Image](img/Build%20for%20Linux/Build%20for%20Linux_7.png "workload")
    
## Building KVSML Converter
### Installing Dependent Libraries

In this paper, KVS and VTK are assumed to be pre-installed. <br>
For the installation method, refer to each library repository.

-   [CCSEPBVR/KVS](https://github.com/CCSEPBVR/KVS)
-   [VTK 9.2以降](https://gitlab.kitware.com/vtk/vtk)

In particular, if you have generated a dynamic library, you can either pass it through the path or copy it to the same directory as the binary on future builds.

### Modifying the Configuration File

Edit CS-IS-PBVR/kvsml_converter/Makefile.def. <br>
In particular, edit the following variables:

- 'KVS_INCLUDE_PATH' or 'KVS_INCLUDE_OPTION' KVS installation location include directory
- 'KVS_LIBRARY_PATH' or 'KVS_LIBRARY_OPTION' KVS installation lib directory
- 'VTK_INCLUDE_PATH' or 'VTK_INCLUDE_OPTION' VTK installation directory <br>
Specify that the include should be 'vtkSmartPointer.h' instead of e.g. 'vtk-9.2/vtkSmartPointer.h'
- 'VTK_LIBRARY_PATH' or 'VTK_LIBRARY_PATH' The lib directory where VTK is installed
- Enable 'CVT_ENABLE_MPI' MPI

### Build

Run 'make' on CS-IS-PBVR/kvsml_converter.

### Installation

After the build succeeds, execute 'make install'. 

### Building the Function Manual

If you have Doxygen installed, you can use the 'doxygen' command to generate manuals in HTML and Latex formats. 
