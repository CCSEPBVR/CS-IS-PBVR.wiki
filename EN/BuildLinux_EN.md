# PBVR Build Guide (Linux)

# Screen Reader Settings
The client application may crash when executed on Linux, so please disable the screen reader.
1. Open System Settings
1. Open Accessibility
1. Disable Screen Reader
<p align="center">
    <img src="img/BuildLinux/08.png" width="80%">
</p>

# Install Compiler (Required)
```
sudo apt install build-essential
```


# Install Qt 6.11.0
1. [Download](https://www.qt.io/ja-jp/download-open-source)

1. Select Components
    - Qt
        - Qt 6.11.0
            - Desktop gcc 64-bit
            - Qt Debug Information Files
            - Additional Libraries
                - Qt WebSockets
    - Qt for Development
        - Build Tools
            - CMake X.X.X
            - Ninja X.X.X
    - Qt Creator
        - Qt Creator X.X.X
        - Debug Symbols
        - Plugin Development

1. Install
1. Add the following to ~/.bashrc
    ```
    export PATH=/Path/To/Qt/6.11.0/gcc_64/bin:$PATH
    ```
1. Apply environment variables
    ```
    source ~/.bashrc
    ```

# Clone PBVR Source Code
```
git clone git@github.com:CCSEPBVR/CS-IS-PBVR.git
```


# Install PBVR Dependencies
## ASSIMP (Optional)
1. [Download](https://github.com/assimp/assimp/releases/tag/v5.0.0)
1. Build
    ```
    cd assimp-5.0.0/
    cmake -DCMAKE_BUILD_TYPE=Release \
          -DASSIMP_BUILD_ZLIB=ON \
          -DBUILD_SHARED_LIBS=OFF \
          .
    make -j$(nproc)
    ```
1. Add the following to ~/.bashrc
    ```
    export KVS_ASSIMP_DIR=/Path/To/assimp-5.0.0
    ```
1. Apply environment variables
    ```
    source ~/.bashrc
    ```

## KVS (Required)
1. Install KVS dependencies
    ```
    sudo apt install freeglut3-dev
    sudo apt install libglew-dev
    ```
1. Add the following to ~/.bashrc
    ```
    export KVS_GLUT_DIR=/usr
    export KVS_GLEW_DIR=/usr
    export KVS_DIR=/Path/To/KVS/install
    export PATH=$KVS_DIR/bin:$PATH
    ```
1. Apply environment variables
    ```
    source ~/.bashrc
    ```
1. Edit CS-IS-PBVR/KVS/kvs.conf
    ```
    KVS_ENABLE_OPENGL                = 1
    KVS_ENABLE_GLU                   = 1
    KVS_ENABLE_GLEW                  = 0
    KVS_ENABLE_OPENMP                = 0
    KVS_ENABLE_DEPRECATED            = 0
    KVS_SUPPORT_CUDA                 = 0
    KVS_SUPPORT_GLUT                 = 1
    KVS_SUPPORT_GLFW                 = 0
    KVS_SUPPORT_FFMPEG               = 0
    KVS_SUPPORT_OPENCV               = 0
    KVS_SUPPORT_QT                   = 1
    KVS_SUPPORT_OPENXR               = 0
    KVS_SUPPORT_PYTHON               = 0
    KVS_SUPPORT_MPI                  = 0
    KVS_SUPPORT_EGL                  = 0
    KVS_SUPPORT_OSMESA               = 0
    KVS_SUPPORT_EXTENDED_FILE_FORMAT = 0
    ```
1. Build
    ```
    export KVS_CPP=g++  # For the gcc compiler (default)
    export KVS_CPP=icpx # For the Intel compiler
    cd CS-IS-PBVR/KVS
    make -j$(nproc)
    make install
    ```

## uWebSockets (Required)
1. Install dependencies
    ```
    sudo apt install libssl-dev
    sudo apt install zlib1g-dev
    ```
1. Clone
    ```
    git clone https://github.com/uNetworking/uWebSockets.git
    ```
1. Build

    Use the following commands on Linux:

    ```
    cd uWebSockets
    git submodule update --init --recursive
    make -j$(nproc) WITH_OPENSSL=1
    ```

    Use the following commands on supercomputers:

    ```
    cd uWebSockets
    git submodule update --init --recursive
    cd uSockets
    make CC=gcc WITH_LTO=0 # For the gcc compiler
    make CC=icx WITH_LTO=0 # For the Intel compiler
    ```

1. Add the following to ~/.bashrc
    ```
    export KVS_UWS_DIR=/Path/To/uWebSockets
    ```
1. Apply environment variables
    ```
    source ~/.bashrc
    ```

## VTK (Optional)
1. Download and extract the VTK source code  
   [Download link (version 9.3.1)](https://gitlab.kitware.com/vtk/vtk/-/archive/v9.3.1/vtk-v9.3.1.zip?ref_type=tags)

2. Build
    ```
    cd /Path/To/VTK-9.3.1
    mkdir build
    cd build
    cmake .. -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=../install
    make -j$(nproc)
    make install
    ```

3. Add the following to ~/.bashrc
    ```
    export VTK_VERSION=9.3
    export VTK_LIB_PATH=/Path/To/VTK-9.3.1/install/lib
    export VTK_INCLUDE_PATH=/Path/To/VTK-9.3.1/install/include/vtk-9.3
    export LD_LIBRARY_PATH=/Path/To/VTK-9.3.1/install/lib:$LD_LIBRARY_PATH
    ```

4. Apply the environment variables
    ```
    source ~/.bashrc
    ```

- When building on Fugaku calculate nodes, you need to have Spack’s Mesa loaded.

# Build Client
- Build with Qt Creator
    1. Open CS-IS-PBVR/Client/pbvr_client.pro in Qt Creator
    1. Change build configuration to release
        <p align="center">
            <img src="img/BuildLinux/03.png" width="80%">
        </p>
    1. Confirm that environment variables are set
        <p align="center">
            <img src="img/BuildLinux/04.png" width="80%">
        </p>
    1. Run qmake
        <p align="center">
            <img src="img/BuildLinux/05.png" width="80%">
        </p>
    1. Build
        <p align="center">
            <img src="img/BuildLinux/06.png" width="80%">
        </p>
    1. Confirm execution
        <p align="center">
            <img src="img/BuildLinux/07.png" width="80%">
        </p>

- Build from Command Line
    ```
    cd CS-IS-PBVR/Client
    mkdir -p build-release
    cd build-release
    qmake ../pbvr_client.pro CONFIG+=release+CONFIG+=c++17
    make -j$(nproc)
    ```

# Build Server
* About pbvr.conf  
In pbvr.conf, you can enable features and specify the compilation environment by modifying variable values.  
This file allows you to switch the build target (filter, server, converter, etc.) and select the compiler and parallelization settings.

    | Variable | Value | Description |
    |----------|--------|------------|
    | PBVR_MACHINE | string | Compilation setting file under arch/ |
    | PBVR_MAKE_FILTER | 0 or 1 | Enable / disable filter support |
    | PBVR_MAKE_SERVER | 0 or 1 | Enable / disable server support |
    | PBVR_MAKE_KVSML_CONVERTER | 0 or 1 | Enable / disable KVSML converter support |
    | PBVR_SUPPORT_VTK | 0 or 1 | Enable / disable VTK support (filter only) |

* Notes on building for supercomputers

    The following compiler and MPI combinations have been verified for building on each supercomputer.

    | System        | Compiler          | MPI                    |
    |---------------|-------------------|------------------------|
    | SGI8600       | intel/2024.2.0    | mpt/2.29               |
    | Odyssey       | gcc-toolset/10    | fjmpi/1.2.42           |
    | Aquarius      | intel/2024.0.0    | impi/2021.11.0         |
    | Miyabi-C      | intel/2023.2.0    | impi/2021.10.0         |
    | Miyabi-G      | gcc/11.4.1        | ompi/4.1.6             |
    | Fugaku (pre)  | compiler/2025.3.2 | mpi/2021.17            |
    | Fugaku (calc) | gcc@12.2.0        | fujitsu-mpi@head-gcc12 |

* Notes on building for Odyssey and Fugaku

    When building for Odyssey and the Fugaku compute nodes (`calc`), use the gcc compiler and Fujitsu MPI to perform a native build on the compute node. Do not cross-compile on the login node using the Fujitsu compiler and Fujitsu MPI.

* About PBVR_MACHINE  
The variable `PBVR_MACHINE` specifies a Makefile configuration file located under the `arch/` directory according to the compilation environment.  
Select the appropriate file depending on the compiler (gcc / Intel, etc.) and parallelization method (sequential / OpenMP / MPI+OpenMP).

    | File Name | Description |
    |------------|------------|
    | Makefile_machine_fujitsu | Sequential build settings using Fujitsu compiler |
    | Makefile_machine_fujitsu_omp | OpenMP build settings using Fujitsu compiler |
    | Makefile_machine_fujitsu_mpi_omp | MPI+OpenMP build settings using Fujitsu compiler |
    | Makefile_machine_gcc | Sequential build settings using gcc |
    | Makefile_machine_gcc_omp | OpenMP build settings using gcc |
    | Makefile_machine_gcc_mpi_omp | MPI+OpenMP build settings using gcc |
    | Makefile_machine_gcc_test | Test build settings using gcc |
    | Makefile_machine_intel | Sequential build settings using Intel compiler |
    | Makefile_machine_intel_omp | OpenMP build settings using Intel compiler |
    | Makefile_machine_intel_mpi_omp | MPI+OpenMP build settings using Intel compiler |
    | Makefile_machine_mac_gcc | Sequential build settings using gcc on macOS |
    | Makefile_machine_mac_gcc_omp | OpenMP build settings using gcc on macOS |
    | Makefile_machine_s86 | Sequential build settings on s86 environment |
    | Makefile_machine_s86_omp | OpenMP build settings on s86 environment |
    | Makefile_machine_s86_mpi_omp | MPI+OpenMP build settings on s86 environment |
    | Makefile_machine_aquarius_mpi_omp | MPI+OpenMP build settings for Aquarius environment |
    | Makefile_machine_odyssey_mpi_omp | MPI+OpenMP build settings for Odyssey environment |
    | Makefile_machine_miyabi_c_mpi_omp | MPI+OpenMP build settings for Miyabi-C environment |
    | Makefile_machine_miyabi_g_mpi_omp | MPI+OpenMP build settings for Miyabi-G environment |
    | Makefile_machine_fugaku_calc_mpi_omp | MPI+OpenMP build settings for Fugaku compute nodes |
    | Makefile_machine_fugaku_prepost_mpi_omp | MPI+OpenMP build settings for Fugaku pre/post nodes |

1. Edit CS-IS-PBVR/Server/pbvr.conf (Example)
    ```
    PBVR_MACHINE=Makefile_machine_gcc_omp
    PBVR_MAKE_FILTER=0
    PBVR_MAKE_SERVER=1
    PBVR_MAKE_KVSML_COMVERTER=0
    PBVR_SUPPORT_VTK=0
    ```

2. Build VizModule and FunctionParser
    ```
    cd CS-IS-PBVR/Server/VizModule
    make clean && make -j$(nproc)
    cd ../FunctionParser
    make clean && make -j$(nproc)
    ```

3. Build Server Program
    ```
    cd CS-IS-PBVR/Server
    make clean && make -j$(nproc)
    ```

    To build a server with extended data format support, the following two steps must be completed **before building the server program**:

    1. Install VTK (see details [here](#vtk-optional))  
    2. Set `KVS_SUPPORT_EXTENDED_FILE_FORMAT` to `1` in `CS-IS-PBVR/KVS/kvs.conf`, then build and install KVS  

4. Build the KVSML Converter (※ VTK is required)
    ```
    cd CS-IS-PBVR/Server/KVSMLConverter
    make clean && make -j$(nproc)
    ```

5. Build the filter program
    ```
    cd CS-IS-PBVR/Server/Filter
    make clean && make -j$(nproc)
    ```

6. Output locations of executables
    The executables are generated at the following locations:
    ```
    CS-IS-PBVR/Server/pbvr_server # Server program
    CS-IS-PBVR/Server/Filter/pbvr_filter # Filter program
    CS-IS-PBVR/Server/KVSMLConverter/Example/Release/kvsml-converter # KVSML Converter
    ```
# Build InSituLib (Required when building CS-IS-PBVR/Server/Example)
```
cd CS-IS-PBVR/Server/InSituLib
make clean && make -j$(nproc)
```
