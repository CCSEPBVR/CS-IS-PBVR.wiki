# KVSML Converter

## Overview
The KVSML converter is a library that converts various file formats used as output in CFD to the KVSML format for CS-PBVR. The output files consist of the KVSML data itself and a PFI/PFL file that describes its metadata.

## Environment requirements

- C++ compiler for C++17
-   GNU Make (excluding Cygwin) or Visual Studio nmake
-   [CCSEPBVR/KVS](https://github.com/CCSEPBVR/KVS)
-   [VTK 9.3 or later](https://gitlab.kitware.com/vtk/vtk)

<!--

## Recommended Environment

- OpenMPI or MS MPI
-  Doxygen

## How to do it

Make sure that you have the paths to the various dynamic libraries in advance, or that you copy the DLLs to bin or below.<br>
 For the binaries under the bin directory of the installation destination, execute the following.

```bash
kvsml-converter <Input File>
```

If you have built with MPI enabled, execute the following for OpenMPI.

```bash
mpirun -np <parallel number> kvsml-converter-mpi <config file>
```

## Configuration File Overview

An example of a configuration file is shown below.

```xml
<kvsmlConverter version="0">
  <target>
    <input>
      <single>
        .. /Example/Input/periodicPiece.vtu
      </single>
    </input>
  </target>
  <target>
    <input meshDeformation="0">
      <serial>
        <directoryPath>
          .. /Example/Input/Hex
        </directoryPath>
        <prefix>hex</prefix>
        <extension>vtu</extension>
      </serial>
    </input>
    <output>
      <directoryPath>
        /tmp/hex
      </directoryPath>
      <prefix>
        output
      </prefix>
    </output>
  </target>
  <target>
    <input>
      <distributed stepId="0" lastStepId="1">
        <directoryPath>
          .. /Example/Input/Pvtu/example_0
        </directoryPath>
        <wildcard>example*.vtu</wildcard>
      </distributed>
      <distributed stepId="1" lastStepId="1">
        <directoryPath>
          .. /Example/Input/Pvtu/example_1
        </directoryPath>
        <wildcard>example*.vtu</wildcard>
      </distributed>
    </input>
    <output>
      <directoryPath>
        /tmp/pvtu
      </directoryPath>
      <prefix>
        output
      </prefix>
    </output>
  </target>
</kvsmlConverter>
```

The version attribute of the kvsmlConterter element must be **specified.<br>
kvsmlConterter/target The element is a collection of files.<br>
The kvsmlConterter/target/input element sets the input file. <br>
Set the following child elements.

- kvsmlConterter/target/input/single The element is configured as a single file.
- kvsmlConterter/target/input/serial The element is configured as a time history file for a single region.
- The kvsmlConterter/target/input/distributed element sets a multi-region single file or a time history file.
- kvsmlConterter/target/input/\*/directoryPath The element is an input file directory.
- The kvsmlConterter/target/input/\*/wildcard element is the file pattern of the input file. It takes precedence over the prefix and extension elements described below.
- The kvsmlConterter/target/input/\*/prefix element is the input file prefix. It can be unspecified.
- The kvsmlConterter/target/input/\*/extension element is the dotless extension of the input file. It can be unspecified.

You can also set the following attributes on the child elements of the kvsmlConterter/target/input element.

| 'single', 'serial' and 'distribution' attributes | Overview                                           |
| -------------------------------------- | ---------------------------------------------- |
| `stepId`                               | Step number. 0 Beginnings. Required for 'distibuted' element |
| `lastStepId`                           | Final step number. Required for the 'distributed' element. |
| 'gridType' | 'Structured' か 'unstructured' |
| `binary`                               | At 1, EnsightGold Binary Format |
| `q`                                    | Plot3D Q file path                          |
| `f`                                    | Plot3D F file path                          |

For each file format, you need to set the following attributes:

| File Format | Attributes to be specified |
| -------------------- | -------------------- |
| \*.vtk               | `gridType`           |
| \*.vtm               | `gridType`           |
| \*.case              | `binary`             |
| \*.xyz               | `q`, `f`, `gridType` |

kvsmlConterter/target/output The element configures the output.<br>
It is also possible to be unspecified.

- The kvsmlConterter/target/output/directoryPath element sets the output directory. If unspecified, it will be output in the same directory as the input.
- The kvsmlConterter/target/output/prefix element sets the output file prefix. If it is not specified, it will be set appropriately, which may result in unintended results.

## Example configuration file

It is stored below Example/Input.

| File Name | Overview |
| ----------------- | --------------------------------------------------- |
| convert\*.xml     | Input files for kvsml-converter and kvsml-converter-mpi. |
| merge-config0.xml | Example of a merge configuration file for multi-block data |

-->

## How to do it

After a successful build, a binary called kvsml-converter will be generated in Example/Release, or in /bin.<br>
The binary converts a input file to KVSML format and saves it in a output directory.<br>
The output file is a set of KVSML files and PFI/PFL files describing its metadata.<br>
Here is how to do it.

```bash
<path>/kvsml-converter <path to Example/Input> <output destination>
```

If the current directory is CS-IS-PBVR/CS_server/KVSMLConverter, the following command is used.

```bash
# path to input file:Example/Input/VTKExamples/src/Testing/Data/fire_ug.vtu
# Destination:fire_ug
Example/Release/kvsml-converter ./Example/Input/VTKExamples/src/Testing/Data/fire_ug.vtu ./fire_ug
```

When executed, the following files will be created.

- A set of KVSML files.
    -   fire_ug_2_00000_0000001_0000001.kvsml
    - fire_ug_2_00000_0000001_0000001_coord.dat
    - fire_ug_2_00000_0000001_0000001_connect.dat
    - fire_ug_2_00000_0000001_0000001_value.dat
-   fire_ug.pfi
- fire_ug.pfl

Convert .vtu time series files to KVSML format as an example of a time series file.<br>
Use wildcards(*) to specify time series files as input files.<br>
For macOS or Linux, input files must be enclosed in single quotes.<br>
For Windows, input files must be specified without single quotation marks.<br>
If the current directory is CS-IS-PBVR/CS_server/KVSMLConverter, the following command is used.

```bash
# path to input file:Example/Input/Tetra/tetra_only_*.vtu
# Destination:Tetra
(macOS or Linux):Example/Release/kvsml-converter 'Example/Input/Tetra/tetra_only_*.vtu' Tetra
(Windows):Example\Release\kvsml-converter.exe Example\Input\Tetra\tetra_only_*.vtu Tetra
```

When executed, the following files will be created.

-   A set of KVSML files.(*:0~9)
    -   tetra_only_1_0000*_0000001_0000001.kvsml
    -   tetra_only_1_00000_0000001_0000001_coord.dat
    -   tetra_only_1_00000_0000001_0000001_connect.dat
    -   tetra_only_1_0000*_0000001_0000001_value.dat
-   tetra_only_1.pfi
-   tetra_only.pfl

### How to Convert NetCDF Files

NetCDF files can now be converted.
Because some datasets require additional input beyond the standard procedure, they are described below.

- Generic, CF, MPAS, and UGRID NetCDF data
    - Can be visualized using the standard procedure.

- POP NetCDF data
    - Not supported.

- CAM NetCDF data
    - Both a main file and a connectivity file must be specified.
    - Specify the main file as the `<input file>`.
    - After starting the program, enter the connectivity file when prompted as follows:

      ```
      Enter the CAM connectivity file path:
      ```

- SLAC NetCDF data
    - Both a mesh file and a mode file must be specified.
    - Specify the mesh file as the `<input file>`.
    - After starting the program, enter the mode file when prompted as follows:

      ```
      Enter the SLAC mode file path or wildcard:
      ```

## Sample List

The following example is stored below.

| File Name            | Function Name           | Overview                                                             |
|----------------------|-------------------------|----------------------------------------------------------------------|
| AVSExample.cpp       | AvsUcd2Kvsml            | Reads AVS UCD files.                                               |
| CgnsExample.cpp      | Cgns2Kvsml              | Reads CGNS files                                                  |
| EnSightExample.cpp    | Case2Kvsml             | Reads EnSight Gold binary files                                   |
| Plot3dExample.cpp    | Plot3d2Kvsml            | Reads PLOT3D files.                                               |
| PvtsExample.cpp      | Pvts2Kvsml              | Reads PVTS format files.                                          |
| PvtuExample.cpp      | Pvtu2Kvsml              | Reads a single PVTU format file.                                  |
| PvtuExample.cpp      | SeriesPvtu2Kvsml        | Distributed loading of time-series PVTU format files.            |
| PvtuExample.cpp      | SeriesPvtu2KvsmlWhole    | PVTU format files for the entire series.                          |
| StlExample.cpp       | Stl2Stl                 | Reads STL files.                                                 |
| StlExample.cpp       | Stl2Kvsml               | Reads STL files.                                                 |
| VtiExample.cpp       | StructuredPoints2Kvsml   | Reads StructuredPoints format (legacy VTK format).               |
| VtiExample.cpp       | Vti2Kvsml               | Reads a single VTI format file.                                   |
| VtiExample.cpp       | SeriesVti2Kvsml         | Reads time-series VTI format files.                               |
| VtmExample.cpp       | AccessToVtm             | Example of accessing VTK MultiBlock data.                        |
| VtmExample.cpp       | SeriesVtm2Kvsml         | Reads VTK MultiBlock files for unstructured grids only.          |
| VtpExample.cpp       | Vtp2Kvsml               | Reads VTP format files.                                          |
| VtrExample.cpp       | Vtr2Kvsml               | Reads VTR format files.                                          |
| VtsExample.cpp       | Vts2Kvsml               | Reads VTS format files.                                          |
| VtuExample.cpp       | Vtu2Kvsml               | Reads VTU format files.                                          |
| VtuExample.cpp       | SeriesVtu2Kvsml         | Reads time-series VTU format files.                               |
| VtuExample.cpp       | PointVtu2Kvsml          | Reads VTU format files for points only.                           |
| VtuExample.cpp       | LineVtu2Kvsml           | Reads VTU format files for lines only.                            |
| VtuExample.cpp       | TriangleVtu2Kvsml       | Reads VTU format files for triangles only.                        |
| NetcdfExample.cpp    | Netcdf2Kvsml            | Reads a single NetCDF file.                                       |
| NetcdfExample.cpp    | SeriesNetCDF2Kvsml      | Reads time-series NetCDF files.                                   |

## List of input examples

It is stored below Example/Input.

| Directory Name         | Overview                                                                                     |
|------------------------|----------------------------------------------------------------------------------------------|
| Hex                    | Hexahedral non-structured lattice.                                                           |
| MultiBlock             | Multi-block with multiple data types.                                                        |
| pbvr_sample_data       | [CCSEPBVR/pbvr_sample_data](https://github.com/CCSEPBVR/pbvr_sample_data) (external repository) |
| Polygon                | Polygon data.                                                                                |
| Pvts                   | Distributed structured lattice.                                                               |
| Pvtu                   | When the series includes mixed elements of the unstructured lattice.                         |
| Tetra                  | Time-series tetrahedral non-structured lattice.                                              |
| TetraAndHex            | Time-series mixed tetrahedral and hexahedral non-structured lattice.                        |
| Triangle               | Triangular element non-structured lattice.                                                  |
| UnstructuredMultiBlock | Time-series mixed element unstructured lattice multi-block.                                 |
| Vertex                 | Nodal element unstructured lattice.                                                          |
| Vti                    | Time-series structured grid.                                                                  |
| VTKExamples            | [Kitware/vtk-examples](https://gitlab.kitware.com/vtk/vtk-examples) (external repository)   |
| VTKSampleData          | NetCDF data (generated by Python scripts).                                                    |


## Links

-   [Remote Visualization Software: PBVR (Particle Based Volume Rendering)](https://ccse.jaea.go.jp/software/PBVR/)
-   [naohisas/KVS: Kyoto Visualization System - GitHub](https://github.com/naohisas/KVS)
-   [CCSEPBVR/KVS](https://github.com/CCSEPBVR/KVS)

