# Building in Windows environment
CS/IS-PBVR is implemented in C++, and can be built by switching between the sequential processing version, the OpenMP version for thread parallel processing, and the MPI + OpenMP version for massively parallel processing by setting it in the config file.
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
    ├── Makefile *2     - Compile the source code under the CS_server
    ├── pbvr.conf *2    - make configuration file
    ├── pbvr.sln
    ├── pbvr.v12.suo
 ├── Client             - OpenGL version of client program (old client)
 ├── Common             - Protocols, Communications, Common Libraries
 ├── Filter             - Filter program
 ├── FunctionParser     - Math Processing Library
 ├── KMATH              - Parallel Random Number Generation Library KMATH
 ├── KVS                - Visualization Library KVS
 ├── Script          
 ├── Server             - Server program
 ├── arch               - Compiler configuration file for each environment
 └── glui               - GUI widget library
```

*1. This KVS is not used in the client program, and this KVS is a proprietary version specialized for parallel visualization processing on the server. 
※2. In the Windows environment, the solution file pbvr.sln for Visual Studio is used instead of Makefile and pbvr.conf. 

Specify the function to be installed by changing the input value of the variable in pbvr.conf.  
The list of variables in pbvr.conf is shown below.

| Variables | Input Values | Description |
|---------------------|-------------|-----------------------------------|
| PBVR_MACHINE        | String | Compilation configuration files under arch/ |
| PBVR_MAKE_CLIENT    | 0 or 1      | Whether or not the OpenGL version of the client is supported|
| PBVR_MAKE_FILTER    | 0 or 1      | Is there support for filters? |
| PBVR_MAKE_SERVER    | 0 or 1      | Server Support |
| PBVR_SUPPORT_KMATH  | 0 or 1      | KMATH support (server only) *1 |
| PBVR_SUPPORT_VTK    | 0 or 1      | VTK Support (Filter Only) |

※1. Since the parallel random number generation library KMATH cannot be used in the Windows version of the server, the sequential random number integer library TinyMT is used.  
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

Execute the pbvr.sln under the 1. CS-IS-PBVR/CS_server directory and start MSVC.

1. If you want to generate a program parallelized by OpenMP, enable OpenMP support in the following project files.
    * Common
    * Filter
    * FunctionParser
    * KVS_Core
    * Server
    
    An example of enabling OpenMP support in the Server project file is shown below.
    1. Right-click on Server.
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_1.png "workload")
    
    1. Select a property.
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_2.png "workload")
    
    1. C/C++ - Enable OpenMP support from > languages to Yes (/openmp).
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_3.png "workload")

1. Make sure your build configuration is Release x64.
![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_4.png "workload")

1. Build - Select Build > Solution to start the build.
![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_5.png "workload")

1. After the build is completed, make sure that the executable module of pbvr_filter.exe (filter) and pbvr_server.exe (server) is generated under CS-IS-PBVR\CS_server x64\Release.

### Filter build for VTK
Set the following environment variables:

| Variables | Value |
|-------------------|-------------------------------------|
| VTK_VERSION       | n.n                                 |
| VTK_LIB_PATH      | d:\environments\VTK\lib             |
| VTK_INCLUDE_PATH  | d:\environments\VTK\include\vtk-n.n |

Here, enter the version of VTK to be used in n.n, and rewrite the path according to the installation environment of the VTK library. 

## Building the Client
This client program is built using the improved [proprietary version of KVS](https://github.com/TO0603/KVS) instead of the original KVS.
* Installing GLUT  
    Download 'freeglut-MSVC-3.0.0-2.mp.zip' from the freeglut [Website](https://www.transmissionzero.co.uk/software/freeglut-devel/) and unzip it. After extraction, arrange it according to the following directory structure.
        
* GLEW Placement  
    Download 'glew-2.1.0-win32.zip' from the [Website](https://glew.sourceforge.net) of GLEW and unzip it. After extraction, arrange it according to the following directory structure.

```
<BASE_DIR>
└── lib
    └── OpenGL
        ├──
        │ ├── freeglut.dll
        │ └── glew32.dll
        ├── include
        │   └── GL
        │       ├── eglew.h
        │       ├── freeglut.h
        │       ├── freeglut_ext.h
        │       ├── freeglut_std.h
        │       ├── glew.h
        │       ├── glut.h
        │       ├── glxew.h
        │       └── wglew.h
        └── lib
            ├── freeglut.lib
            ├── glew32.lib
            └── glew32s.lib
```

When deployment is complete, set the following user environment variables.

|variable|value|
|:--|:--|
|KVS_GLUT_DIR|< BASE_DIR>\OpenGL
|KVS_GLEW_DIR|< BASE_DIR>\OpenGL
|Path|&lt; BASE_DIR&gt;¥OpenGL¥bin

* KVS library installation  
Launch "x64 Native Tools Command Prompt for VS 2022" and navigate to the installation destination of your choice. After that, clone the KVS library for QTPBVR. 

```
git clone git@github.com:TO0603/KVS.git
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
KVS_ENABLE_GLEW       = 1
KVS_ENABLE_OPENMP     = 0
KVS_ENABLE_DEPRECATED = 0

KVS_SUPPORT_CUDA      = 0
KVS_SUPPORT_GLUT      = 1
KVS_SUPPORT_GLFW      = 0
KVS_SUPPORT_FFMPEG    = 0
KVS_SUPPORT_OPENCV    = 0
KVS_SUPPORT_QT        = 1
KVS_SUPPORT_OPENXR    = 0 # Set to 1 if ImGui and OpenXR-SDK are installed.
KVS_SUPPORT_PYTHON    = 0
KVS_SUPPORT_MPI       = 0
KVS_SUPPORT_EGL       = 0
KVS_SUPPORT_OSMESA    = 0
```

After editing, set the following user environment variables and restart the prompt.

|variable|value|
|:--|:--|
|KVS_DIR|&lt; BASE_DIR&gt; ¥KVS¥install

After rebooting, < BASE_DIR&gt; Go to \KVS and build and install. 

```
c:¥>cd <BASE_DIR>¥lib¥KVS
<BASE_DIR>¥lib¥KVS>nmake
    ~~Wait until the build is complete~~
<BASE_DIR>¥lib¥KVS>nmake install
```

* QTPBVR build  
Open the QTPBVR.pro under the 1. CS-IS-PBVR/QTPBVR/ directory with QtCreator.  
    If "Valid settings not found" is displayed when it opens, click the "OK" button.
    On the project settings screen, check the "Desktop Qt 6.2.4 MSVC2019 64bit" kit and click the "Configure Project" button.
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_6.png "workload")

1. Switch the build setting to Release.
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_7.png "workload")

1. Scroll down and make sure the environment variable KVS_DIR is set.
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_8.png "workload")
    
1. Check the settings in qtpbvr.conf from the edit menu. If you want to load .fbx or .3ds formats, set PBVR_SUPPORT_FBX and PBVR_SUPPORT_3DS to 1, and provide the full paths to the FBXSDK and Assimp library include and lib directories. If you want to display visualization results on an HMD using OpenXR, set DESKTOP_SCREEN_MODE = 0 and OPENXR_SCREEN_MODE = 1.
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_9.png "workload")

1. Right-click on the project and click "Run qmake".
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_10.png "workload")
    
1. After qmake is complete, right-click on the project and click "Build".
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_11.png "workload")
    
1. After the build is completed, make sure that you can execute QTPBVR with the play mark at the bottom left of the screen or Ctrl+R.
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_12.png "workload")
    
## Building KVSML Converter
### Installing Dependent Libraries

In this paper, KVS and VTK are assumed to be pre-installed. <br>
For the installation method, refer to each library repository.

-   [CCSEPBVR/KVS](https://github.com/CCSEPBVR/KVS)
-   [VTK 9.2 or later](https://gitlab.kitware.com/vtk/vtk)

In particular, if you have generated a dynamic library, you can either pass it through the path or copy it to the same directory as the binary on future builds.

### Modifying the Configuration File

CS-IS-PBVR/kvsml_converter/Makefile.vs.defを編集する。 <br>
In particular, edit the following variables:

- 'KVS_INCLUDE_PATH' or 'KVS_INCLUDE_OPTION' KVS installation location include directory
- 'KVS_LIBRARY_PATH' or 'KVS_LIBRARY_OPTION' KVS installation lib directory
- 'VTK_INCLUDE_PATH' or 'VTK_INCLUDE_OPTION' VTK installation directory <br>
Specify that the include should be 'vtkSmartPointer.h' instead of e.g. 'vtk-9.2/vtkSmartPointer.h'
- 'VTK_LIBRARY_PATH' or 'VTK_LIBRARY_PATH' The lib directory where VTK is installed
- Enable 'CVT_ENABLE_MPI' MPI

### Build

Run 'nmake /A' on CS-IS-PBVR/kvsml_converter.

### Installation

After the build is successful, execute 'nmake install'. 

### Building the Function Manual

If you have Doxygen installed, you can use the 'doxygen' command to generate manuals in HTML and Latex formats.

