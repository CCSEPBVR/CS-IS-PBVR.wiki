# Building an environment on Windows
## Installing Visual Studio
When building PBVR in a Windows environment, Visual Studio 2022 is used.
If you do not have it installed, download it from Microsoft's [Website](https://visualstudio.microsoft.com/ja/vs/community/) and launch the Visual Studio Installer. 
Next, select Install Visual Studio 2022 and check the following components:

* Select "Desktop development with C++" from "Workload".
* Select the following from the "Individual Components" section:
    * Windows 11 SDK
    * C++ ATL for latest v143 build tools (x86 and x64)
    * C++ CMake Tools for Windows

! [Local Image] (img/Setup%20for%20Windows/Setup%20for%20Windows_1.png "workload")
! [Local Image] (img/Setup%20for%20Windows/Setup%20for%20Windows_2.png "workload")
! [Local Image] (img/Setup%20for%20Windows/Setup%20for%20Windows_3.png "workload")

After selecting the components, click the "Install" button at the bottom right to start the installation.
When the installation is complete, confirm that "x64 Native Tools Prompt for VS 2022" can be launched. 

## Install FBXSDK (optional)
If you want to visualize .fbx format files in a client program, you need to install FBXSDK library. The steps are shown below. 
- Select Download SDK for Windows from the [Website](https://aps.autodesk.com/developer/overview/fbx-sdk) and download fbx2XXXXX_fbxsdk_vs2022_win.exe.
- Run the fbx2XXXXX_fbxsdk_vs2022_win.exe and follow the installer to complete the installation.

## Install Assim (optional)
If you want to visualize .3ds format files in a client program, you need to install the Assimp library. The steps are shown below. 
- Download and extract the source code from the [Website](https://github.com/assimp/assimp/releases/tag/v5.0.0).
- Move to assimp-5.0.0¥ in the "x64 Native Tools Command Prompt for VS 2022" and execute the following command.
    ```
    cmake .. -G "Visual Studio 17 2022“
    MSBuild Assimp.sln /t:clean; rebuild /p:Configuration=Release; Platoform="x64“
    MSBuild Assimp.sln /t:clean; rebuild /p:Configuration=Debug; Platoform="x64“
    ```

- After the build is completed, confirm that (assimp-vc143-mt.lib/assimp-vc143-mtd.lib) is generated in assimp-5.0.0\lib\(Release/Debug) and set the following environment variables.

    |variable|value|
    |:--|:--|
    |Path|&lt; BASE_DIR&gt;¥assimp-5.0.0¥bin¥Release|
    |Path|< BASE_DIR>\assimp-5.0.0\bin\Debug|


## Installing Qt & QtCreator
Download and run the installer for the open source version of Qt from the Qt official [Website](https://www.qt.io/ja-jp/download-open-source).
Select the directory where you want to install Qt, check Custom Install, and check the following components on the component selection screen.

* Qt 6.2.4 > MSVC 2019 64-bit
* Qt 6.2.4 > Qt Debug Information Files
* Developer and Designer Tools > Qt Creator 
* Developer and Designer Tools > Qt Creator CDB Debugger Support
* Developer and Designer Tools > Debugger Tools for Windows
* Developer and Designer Tools > CMake 
* Developer and Designer Tools > Ninja 1.10.0

! [Local Image] (img/Setup%20for%20Windows/Setup%20for%20Windows_4.png "workload")

After selecting the components, proceed with the permission of the license agreement and the setting of shortcut registration to start the installation.  
After the installation is complete, set the following user environment variables.

|variable|value|
|:--|:--|
|Path|C:¥Qt¥6.2.4¥msvc2019_64¥bin
