# PBVR Build Guide (Windows)
* Use **x64 Native Tools Command Prompt for VS 2022** as the command prompt.

# Install Visual Studio 2022 (Required)
1. [Download](https://visualstudio.microsoft.com/ja/vs/community/)

1. From Workloads, select **Desktop development with C++**
    <p align="center">
        <img src="img/BuildWindows/01.png" width="80%">
    </p>
1. From Individual components, select the following:
    - Windows 11 SDK
    - C++ ATL for latest v143 build tools (x86 and x64)
    - C++ CMake tools for Windows
    <p align="center">
        <img src="img/BuildWindows/02.png" width="80%">
    </p>
    <p align="center">
        <img src="img/BuildWindows/03.png" width="80%">
    </p>    

# Install Qt 6.2.4
1. [Download](https://www.qt.io/ja-jp/download-open-source)

1. Enable the Archive checkbox
    <p align="center">
        <img src="img/BuildWindows/04.png" width="80%">
    </p>

1. Select Components
    - Qt
        - Qt 6.2.4
            - MSVC 2019 64-bit
            - Qt Debug Information Files
            - Additional Libraries
                - Qt WebSockets
        - Build Tools
            - CMake X.X.X
            - Ninja X.X.X
    - Qt Creator
        - Qt Creator X.X.X
        - CDB Debugger Support
        - Debug Symbols
        - Plugin Development

    <p align="center">
        <img src="img/BuildWindows/05.png" width="80%">
    </p>

1. Install
1. Add environment variable
    | Variable Name | Value |
    |--------|-----|
    | Path   | C:\Qt\6.2.4\msvc2019_64\bin |

1. Configure Qt Creator
    1. Open Qt Creator
    1. Edit (E) -> Preferences
        <p align="center">
            <img src="img/BuildWindows/16.png" width="80%">
        </p>
    1. Select Kits
    1. Select **Desktop Qt 6.2.4 MSVC2019**
    1. Confirm that the compiler in use is from **MSVC2022**
        <p align="center">
            <img src="img/BuildWindows/17.png" width="80%">
        </p>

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
    cmake -G "Visual Studio 17 2022"
    MSBuild Assimp.sln /t:clean;rebuild /p:Configuration=Release;Platoform="x64"
    MSBuild Assimp.sln /t:clean;rebuild /p:Configuration=Debug;Platoform="x64"
    ```
1. Add environment variables
    | Variable Name | Value |
    |--------|-----|
    | KVS_ASSIMP_DIR | \Path\To\assimp-5.0.0 |
    | Path | \Path\To\assimp-5.0.0\bin\Release |
    | Path | \Path\To\assimp-5.0.0\bin\Debug |

## KVS (Required)
1. Install KVS dependencies
    1. GLUT (Required for client only)
        - [Download](https://www.transmissionzero.co.uk/software/freeglut-devel/)
    1. GLEW (Required for client only)
        - [Download](https://glew.sourceforge.net)
    
    1. Place them as follows (use x64 .dll and .lib files)
        ```
        <BASE_DIR>
        └── lib
            └── OpenGL
                ├── bin
                │   ├── freeglut.dll
                │   └── glew32.dll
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
    1. Using OpenXR (Optional for client only)
        - Only if you want to use OpenXR on the client to display the visualization on an HMD.
        1. SteamVR
            1. [Download](https://store.steampowered.com/app/250820/SteamVR/)
            1. Launch SteamVR and select Settings from the menu
                <p align="left">
                    <img src="img/BuildWindows/06.png" width="20%">
                </p>
            1. In OpenXR, set **SteamVR** as the OpenXR runtime
                <p align="left">
                    <img src="img/BuildWindows/07.png" width="50%">
                </p>
            1. Confirm that the current OpenXR runtime is SteamVR
                <p align="left">
                    <img src="img/BuildWindows/08.png" width="50%">
                </p>

        1. imgui
            1. Clone
                ```
                git clone https://github.com/ocornut/imgui.git
                cd imgui
                git checkout v1.91.0
                ```
            1. Install
                ```
                mkdir include
                cd include
                mkdir imgui
                cd imgui
                xcopy "..\..\*.h" .
                xcopy "..\..\*.cpp" .
                xcopy "..\..\backends\imgui_impl_opengl3*" .
                ```
                The following directory structure is expected:
                ```
                <BASE_DIR>
                └─lib
                  └─imgui
                    ├─.github
                    ├─backends
                    ├─docs
                    ├─examples
                    ├─include
                    │  └─imgui
                    │    ├─imconfig.h
                    │    ├─imgui.cpp
                    │    ├─imgui.h
                    │    ├─imgui_demo.cpp
                    │    ├─imgui_draw.cpp
                    │    ├─imgui_impl_opengl3.cpp
                    │    ├─imgui_impl_opengl3.h
                    │    ├─imgui_impl_opengl3_loader.h
                    │    ├─imgui_internal.h
                    │    ├─imgui_tables.cpp
                    │    ├─imgui_widgets.cpp
                    │    ├─imstb_rectpack.h
                    │    ├─imstb_textedit.h
                    │    └─imstb_truetype.h
                    └─misc
                ```
            1. Add environment variable
                | Variable Name | Value |
                |--------|-----|
                | KVS_IMGUI_DIR | Path\To\imgui |
        
        1. OpenXR-SDK
            1. Clone
                ```
                git clone https://github.com/KhronosGroup/OpenXR-SDK.git
                cd OpenXR-SDK
                git checkout release-1.0.34
                ```
            1. Build
                ```
                mkdir build
                cd build
                cmake .. -G "Visual Studio 17 2022" -A x64 -D DYNAMIC_LOADER=ON
                MSBuild OPENXR.sln /t:clean;rebuild /p:Configuration=Release;Platoform="x64"
                MSBuild OPENXR.sln /t:clean;rebuild /p:Configuration=Debug;Platoform="x64"
                cd ..
                mkdir bin
                mkdir lib
                xcopy "build\src\loader\Release\openxr_loader.dll" bin
                xcopy "build\src\loader\Release\openxr_loader.lib" lib
                ```
            1. Add environment variable
                | Variable Name | Value |
                |--------|-----|
                | KVS_OPENXR_DIR | Path\To\OpenXR-SDK |

1. Add environment variables
    | Variable Name | Value |
    |--------|-----|
    | KVS_GLUT_DIR | \Path\To\OpenGL |
    | KVS_GLEW_DIR | \Path\To\OpenGL |
    | KVS_DIR | \Path\To\CS-IS-PBVR\KVS\install |
    | Path | %KVS_DIR%\bin |
    | Path | \Path\To\OpenGL\bin |

1. Edit CS-IS-PBVR/KVS/kvs.conf (Example)
    - If you use OpenXR, set KVS_SUPPORT_OPENXR to 1.
        ```
        KVS_ENABLE_OPENGL                = 1
        KVS_ENABLE_GLU                   = 1
        KVS_ENABLE_GLEW                  = 1
        KVS_ENABLE_OPENMP                = 0
        KVS_ENABLE_DEPRECATED            = 0
        KVS_SUPPORT_CUDA                 = 0
        KVS_SUPPORT_GLUT                 = 1
        KVS_SUPPORT_GLFW                 = 0
        KVS_SUPPORT_FFMPEG               = 0
        KVS_SUPPORT_OPENCV               = 0
        KVS_SUPPORT_QT                   = 1
        KVS_SUPPORT_OPENXR               = 1
        KVS_SUPPORT_PYTHON               = 0
        KVS_SUPPORT_MPI                  = 0
        KVS_SUPPORT_EGL                  = 0
        KVS_SUPPORT_OSMESA               = 0
        KVS_SUPPORT_EXTENDED_FILE_FORMAT = 0
        ```
1. Build
    ```
    cd CS-IS-PBVR/KVS
    nmake
    nmake install
    ```

## uWebSockets (Required)
1. Install dependencies
    ```
    git clone https://github.com/microsoft/vcpkg.git
    cd vcpkg
    bootstrap-vcpkg.bat
    vcpkg.exe install uwebsockets:x64-windows-static
    vcpkg.exe install zlib:x64-windows-static
    ```

1. Add environment variable
    | Variable Name | Value |
    |--------|-----|
    | VCPKG_ROOT | \Path\To\vcpkg |

## VTK (Optional)
This section describes the procedure for installing VTK Version 9.3.1 by configuring it with CMake-gui and building it with Visual Studio.
1. Set `Where is the source code` to `/Path/To/VTK-9.3.1`
2. Set `Where to the build the binaries` to `/Path/To/VTK-9.3.1/build`
3. Set the following items
   - BUILD_SHARED_LIBS: ON
   - CMAKE_BUILD_TYPE: Release
   - CMAKE_INSTALL_PREFIX: /Path/To/VTK-9.3.1/install
4. Press the "Configure" button
5. Press the "Generate" button
6. Press the "Open Project" button to open Visual Studio
7. Right-click the `ALL_BUILD` project and select `Build` to start the build
8. Right-click the `INSTALL` project and select `Build` to start installation
9. Add environment variables
   | Variable Name     | Value                                      |
   |-------------------|--------------------------------------------|
   | VTK_VERSION       | 9.3                                        |
   | VTK_LIB_PATH      | /Path/To/VTK-9.3.1/install/lib             |
   | VTK_INCLUDE_PATH  | /Path/To/VTK-9.3.1/install/include/vtk-9.3 |
   | PATH              | /Path/To/VTK-9.3.1/install/bin             |

If the build fails, comment out or delete lines 130 to 132 of `vtkSMPToolslmpl.txx` under `Header Files` in the `CommonCore` project.
```
130: //--------------------------------------------------------------------------------
131: template <>
132: bool vtkSMPToolsImpl<BackendType::STDThread>::IsParallelScope();
```

# Build Client
- Build with Qt Creator
    1. Open CS-IS-PBVR/Client/pbvr_client.pro in Qt Creator
    1. Change build configuration to release
        <p align="center">
            <img src="img/BuildWindows/09.png" width="80%">
        </p>
    1. Confirm that environment variables are set
        <p align="center">
            <img src="img/BuildWindows/10.png" width="80%">
        </p>
    1. Run qmake
        <p align="center">
            <img src="img/BuildWindows/11.png" width="80%">
        </p>
    1. Build
        <p align="center">
            <img src="img/BuildWindows/12.png" width="80%">
        </p>
    1. Confirm execution

    - Build with OpenXR
        1. Edit CS-IS-PBVR\Client\SETTINGS.pri (line 136)
            ```
            DEFINES += OPENXR_SCREEN # option
            ```
        1. qmake
        1. Build
        1. Run

# Build Server
1. Open CS-IS-PBVR/Server/pbvr_server.sln in Visual Studio 2022
1. Switch to Release
    <p align="center">
        <img src="img/BuildWindows/14.png" width="80%">
    </p>
1. Enable OpenMP (Recommended)
    1. Right-click FunctionParser, pbvr_server, and VizModule → Properties
    <p align="center">
        <img src="img/BuildWindows/18.png" width="80%">
    </p>
    1. C/C++ → Language → OpenMP Support → Yes (/openmp)
    <p align="center">
        <img src="img/BuildWindows/19.png" width="80%">
    </p>

1. To build the server without extended data format support, right-click the `pbvr_server` project and select `Build`. To build the server with extended data format support, right-click the `pbvr_server_vtk` project and select `Build`.

1. Confirm that it can be executed with Ctrl + F5. The project shown in bold in the figure below is executed. To change the project to execute, right-click the solution, select `Configure Startup Projects`, and change `Single startup project` in the dialog shown below.

<img src="img/BuildWindows/20.png" width="45%">
<img src="img/BuildWindows/21.png" width="45%">
