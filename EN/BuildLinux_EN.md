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


# Install Qt 6.2.4
1. [Download](https://www.qt.io/ja-jp/download-open-source)

1. Enable the Archive checkbox
    <p align="center">
        <img src="img/BuildLinux/01.png" width="80%">
    </p>

1. Select Components
    - Qt
        - Qt 6.2.4
            - Desktop gcc 64-bit
            - Qt Debug Information Files
            - Additional Libraries
                - Qt WebSockets
        - Build Tools
            - CMake X.X.X
            - Ninja X.X.X
    - Qt Creator
        - Qt Creator X.X.X
        - Debug Symbols
        - Plugin Development

    <p align="center">
        <img src="img/BuildLinux/02.png" width="80%">
    </p>

1. Install
1. Add the following to ~/.bashrc
    ```
    export PATH=/Path/To/Qt/6.2.4/gcc_64/bin:$PATH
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
    ```
    cd uWebSockets
    git submodule update --init --recursive
    make -j$(nproc) WITH_OPENSSL=1
    ```
1. Add the following to ~/.bashrc
    ```
    export KVS_UWS_DIR=/Path/To/uWebSockets
    ```
1. Apply environment variables
    ```
    source ~/.bashrc
    ```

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

---

* About PBVR_MACHINE  
The variable `PBVR_MACHINE` specifies a Makefile configuration file located under the `arch/` directory according to the compilation environment.  
Select the appropriate file depending on the compiler (gcc / Intel, etc.) and parallelization method (sequential / OpenMP / MPI+OpenMP).

    | File Name | Description |
    |------------|------------|
    | Makefile_machine_aquarius_mpi_omp | MPI+OpenMP build settings for Aquarius environment |
    | Makefile_machine_fujitsu | Sequential build settings using Fujitsu compiler |
    | Makefile_machine_fujitsu_mpi_omp | MPI+OpenMP build settings using Fujitsu compiler |
    | Makefile_machine_fujitsu_omp | OpenMP build settings using Fujitsu compiler |
    | Makefile_machine_gcc | Sequential build settings using gcc |
    | Makefile_machine_gcc_mpi_omp | MPI+OpenMP build settings using gcc |
    | Makefile_machine_gcc_omp | OpenMP build settings using gcc |
    | Makefile_machine_gcc_test | Test build settings using gcc |
    | Makefile_machine_intel | Sequential build settings using Intel compiler |
    | Makefile_machine_intel_mpi_omp | MPI+OpenMP build settings using Intel compiler |
    | Makefile_machine_intel_omp | OpenMP build settings using Intel compiler |
    | Makefile_machine_mac_gcc | Sequential build settings using gcc on macOS |
    | Makefile_machine_mac_gcc_omp | OpenMP build settings using gcc on macOS |
    | Makefile_machine_miyabi_c_mpi_omp | MPI+OpenMP build settings on Miyabi (C compiler) |
    | Makefile_machine_miyabi_g_mpi_omp | MPI+OpenMP build settings on Miyabi (GNU compiler) |
    | Makefile_machine_s86 | Sequential build settings on s86 environment |
    | Makefile_machine_s86_mpi_omp | MPI+OpenMP build settings on s86 environment |
    | Makefile_machine_s86_omp | OpenMP build settings on s86 environment |

1. Edit CS-IS-PBVR/Server/pbvr.conf (Example)
    ```
    PBVR_MACHINE=Makefile_machine_gcc_omp
    PBVR_MAKE_FILTER=0
    PBVR_MAKE_SERVER=1
    PBVR_MAKE_KVSML_COMVERTER=0
    PBVR_SUPPORT_VTK=0
    ```

1. Build VizModule and FunctionParser
    ```
    cd CS-IS-PBVR/Server/VizModule
    make clean && make -j$(nproc)
    cd ../FunctionParser
    make clean && make -j$(nproc)
    ```

1. Build Server Program
    ```
    cd CS-IS-PBVR/Server
    make clean && make -j$(nproc)
    ```

# Build InSituLib (Required when building CS-IS-PBVR/Server/Example)
```
cd CS-IS-PBVR/Server/InSituLib
make clean && make -j$(nproc)
```
