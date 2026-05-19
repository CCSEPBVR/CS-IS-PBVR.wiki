# PBVR Build Guide (Mac)

# Install Compiler (Required)
```
xcode-select --install
```
<p align="center">
    <img src="img/BuildMac/01.png" width="70%">
</p>

# Install Homebrew
1. [Download](https://brew.sh/ja/)
1. Add the following to ~/.zshrc
    ```
    export PATH=/opt/homebrew/bin:$PATH
    ```
1. Apply environment variables
    ```
    source ~/.zshrc
    ```

# Install Qt 6.2.4
1. [Download](https://www.qt.io/ja-jp/download-open-source)

1. Enable the Archive checkbox
    <p align="center">
        <img src="img/BuildMac/02.png" width="80%">
    </p>

1. Select Components
    - Qt
        - Qt 6.2.4
            - macOS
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
1. Install
1. Add the following to ~/.zshrc
    ```
    export PATH=/Path/To/Qt/6.2.4/macos/bin:$PATH
    ```
1. Apply environment variables
    ```
    source ~/.zshrc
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
    cd assimp-5.0.0
    cmake -DCMAKE_OSX_ARCHITECTURES="arm64" -DCMAKE_OSX_DEPLOYMENT_TARGET="14.4" -DCMAKE_BUILD_TYPE=Release -DASSIMP_BUILD_ZLIB=on -DBUILD_SHARED_LIBS=off CMakeLists.txt
    make -j$(nproc)
    ```
    - If the following error occurs
        ```
        CMake Error at CMakeLists.txt:39 (CMAKE_MINIMUM_REQUIRED):
        Compatibility with CMake < 3.5 has been removed from CMake.

        Update the VERSION argument <min> value.  Or, use the <min>...<max> syntax
        to tell CMake that the project requires at least <min> but has been updated
        to work with policies introduced by <max> or earlier.

        Or, add -DCMAKE_POLICY_VERSION_MINIMUM=3.5 to try configuring anyway.
        ```
        - Run the following command and rebuild
            ```
            find . -name CMakeLists.txt -type f \
            -exec sed -i '' -E \
            's/cmake_minimum_required[[:space:]]*\([[:space:]]*VERSION[[:space:]]*[0-9.]+[[:space:]]*\)/cmake_minimum_required(VERSION 3.5)/I' \
            {} +
            ```
1. Add the following to ~/.zshrc
    ```
    export KVS_ASSIMP_DIR=/Path/To/assimp-5.0.0
    ```
1. Apply environment variables
    ```
    source ~/.zshrc
    ```

## KVS (Required)
1. Add the following to ~/.zshrc
    ```
    export KVS_DIR=/Path/To/KVS/install
    export PATH=$KVS_DIR/bin:$PATH
    ```
1. Apply environment variables
    ```
    source ~/.zshrc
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
1. Install uWebSockets dependencies
    ```
    brew install openssl@3
    brew install zlib
    ```
1. Clone
    ```
    git clone https://github.com/uNetworking/uWebSockets.git
    ```
1. Build
    ```
    cd uWebSockets
    git submodule update --init --recursive
    OPENSSL_ROOT_DIR=$(brew --prefix openssl) CFLAGS="-I$(brew --prefix openssl)/include" LDFLAGS="-L$(brew --prefix openssl)/lib" WITH_OPENSSL=1 make -j8
    ```
1. Add the following to ~/.zshrc
    ```
    export KVS_UWS_DIR=/Path/To/uWebSockets
    ```
1. Apply environment variables
    ```
    source ~/.zshrc
    ```
## openmp (Recommended)
```
brew install libomp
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
    export DYLD_LIBRARY_PATH=/Path/To/VTK-9.3.1/install/lib:$DYLD_LIBRARY_PATH
    ```

4. Apply the environment variables
    ```
    source ~/.zshrc
    ```

# Build Client
- Build with Qt Creator
    1. Open CS-IS-PBVR/Client/pbvr_client.pro in Qt Creator
    1. Change build configuration to release
        <p align="center">
            <img src="img/BuildMac/03.png" width="80%">
        </p>
    1. Set environment variables
        <p align="center">
            <img src="img/BuildMac/04.png" width="80%">
        </p>
    1. Run qmake
        <p align="center">
            <img src="img/BuildMac/05.png" width="80%">
        </p>
    1. Build
        <p align="center">
            <img src="img/BuildMac/06.png" width="80%">
        </p>
    1. Confirm that it runs successfully
        <p align="center">
            <img src="img/BuildMac/07.png" width="80%">
        </p>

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
    PBVR_MACHINE=Makefile_machine_mac_gcc_omp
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

4. Build the server program
    ```
    cd CS-IS-PBVR/Server
    make clean && make -j$(nproc)
    ```

    To build a server with extended data format support, the following two steps must be completed **before building the server program**:

    1. Install VTK (see details [here](#vtk-optional))  
    2. Set `KVS_SUPPORT_EXTENDED_FILE_FORMAT` to `1` in `CS-IS-PBVR/KVS/kvs.conf`, then build and install KVS  

5. Build the KVSML Converter (※ VTK is required)
    ```
    cd CS-IS-PBVR/Server/KVSMLConverter
    make clean && make -j$(nproc)
    ```

6. Build the filter program
    ```
    cd CS-IS-PBVR/Server/Filter
    make clean && make -j$(nproc)
    ```

7. Output locations of executables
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
