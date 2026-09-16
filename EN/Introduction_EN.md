# Introduction

CS-IS-PBVR is a scientific visualization application designed based on Particle-Based Volume Rendering (PBVR).  
This application targets three-dimensional volume data obtained from simulations or measurement instruments. In addition to standard visualization functions such as volume rendering and isosurfaces, it supports multivariate visualization and 3D point cloud visualization.

By utilizing an optimized and distributed PBVR framework, it enables high-speed remote visualization of large-scale time-series volume data stored at remote locations. As remote visualization methods, users can choose between Client-Server (CS) visualization, which visualizes volume data stored on remote storage, and In-Situ (IS) visualization, which performs visualization simultaneously within the same environment as the simulation.

This application is developed at the Center for Computational Science & e-Systems (CCSE), Japan Atomic Energy Agency (JAEA).

PBVR generates volume-rendered images by converting volume data into compressed visualization particles and projecting them onto the screen. The framework configuration of CS-IS-PBVR is shown in the figure below.

In CS-PBVR, particle generation and particle projection are divided between a remote server and the user's local PC. Remote visualization is achieved by transmitting visualization particles between them. Visualization parameters specified by the user, such as color and opacity, are also transmitted, enabling interactive data exploration.

In IS-PBVR, the particle generation process coupled with the simulation outputs particle files to storage. An In-Situ control program running on the login node sends them to the user PC, enabling interactive visualization without interrupting the simulation. Visualization parameters specified by the user are written to storage by the In-Situ control program, and the particle generation process checks them at each simulation time step update, enabling interactive data exploration.

In CS-IS-PBVR, the GUI running on the user PC is constructed using a common program for both CS and IS modes.

<p align="center">
    <img src="img/Introduction/01.png" width="80%">
</p>

---

# Supported Data Formats in CS-PBVR

CS-PBVR consists of a server program that converts volume data into visualization particles and a client program that displays images.  
The server program supports the following data formats:

- VTK Legacy (ASCII, Binary)
- VTK XML (ASCII, Binary)
- EnSight Gold (ASCII, Binary)
- CGNS (Binary only)
- Plot3D (ASCII, Binary)
- AVS (ASCII, Binary)
- STL (ASCII, Binary)
- NetCDF (Binary only)

<p align="center">
    <img src="img/Introduction/02.png" width="80%">
</p>

The server program also supports the KVSML format, an XML-based proprietary visualization data format. By using the KVSML Converter (a program independent of PBVR), the above data formats can be converted into KVSML format.

Since the KVSML Converter supports parallel reading using MPI, it enables efficient loading of large-scale datasets on supercomputers and other large computing systems. In addition, a filter program is provided to spatially partition large-scale volume data and output it in KVSML format for parallel processing on storage systems.

---

# Supported Simulations in IS-PBVR

IS-PBVR supports OpenFOAM. By inserting visualization functions into the simulation source code, visualization processing can be performed simultaneously within the same environment as the computation.

It also supports simulations written in C/C++/Fortran.  
Regarding simulation meshes, the following types are supported:

- Structured grids  
- Unstructured grids  
- Block Structured AMR grids  

---

# Support for Textured Polygon Data

The CS-IS-PBVR client program supports rendering textured polygon data.  
The following formats are supported:

- FBX format  
- 3DS format  

---

# Source Code Structure

<!-- FIXME: Please confirm whether the source code structure below is correct (original text preserved for reference). -->
<!--
The source code of the CS/IS-PBVR GUI application running on the user PC is stored in the QTPBVR directory.  
The CS-PBVR server program is stored in the CS_server directory.  
The KVSML Converter is stored in the kvsml_converter directory.  
The IS-PBVR particle generation program and the In-Situ control program are stored in the IS_DaemonAndSampler directory.  
Hereafter, the In-Situ control program is referred to simply as the daemon.
-->

The source code of the CS-IS-PBVR GUI application running on the user PC is located in the `Client/` directory.  
The CS-IS-PBVR server program is located in the `Server/` directory.  
The KVSML Converter is located in the `KVSMLConverter/` directory.

---

# Wiki Structure

## Binary Installation

- [Installation of Distributed Binaries](Binary_EN)

## Build from Source

Environment setup and build instructions for each OS:

- [Windows](BuildWindows_EN)
- [Mac](BuildMac_EN)
- [Linux](BuildLinux_EN)

## Programs

- Client program details and startup instructions (CS-IS-PBVR)  
  [Client](Client_EN)  
  ├ [MainWindow](MainWindow_EN)  
  ├ [Preference](Preference_EN)  
  ├ [Communication](Communication_EN)  
  ├ [AnimationControl](AnimationControl_EN)  
  ├ [GlyphEditor](GlyphEditor_EN)  
  ├ [ObjectEditor](ObjectEditor_EN)  
  ├ [PlotOverLineEditor](PlotOverLineEditor_EN)  
  ├ [PlotOverTimeEditor](PlotOverTimeEditor_EN)  
  ├ [PointSizeControl](PointSizeControl_EN)  
  ├ [RepetitionLevelControl](RepetitionLevelControl_EN)  
  ├ [ShadingControl](ShadingControl_EN)  
  ├ [TransferFunctionEditor](TransferFunctionEditor_EN)  
  └ [VolumeTransform](VolumeTransform_EN)

- Server program details and startup instructions  
  [Server](Server_EN)

- KVSML Converter details and startup instructions  
  [KVSML Converter](KVSMLConverter_EN)

- Filter program details and startup instructions  
  [Filter](Filter_EN)

## IS-PBVR Developer Information

- Required settings for the particle generation program  
  [In-Situ Setup](InSituSetup_EN)

- How to integrate the particle sampler into simulation code  
  [Particle Sampler](ParticleSampler_EN)

## Usage

- [CS-IS-PBVR Tutorial](Tutorial_EN)

---

# System Requirements

CS-IS-PBVR is developed in C++, using OpenGL for rendering, the KVS visualization library for visualization processing, and Qt for the GUI. It runs cross-platform on Windows, Mac, and Linux, and is available on the SGI8600 supercomputer owned by JAEA.

| Platform | OS | Compiler | Client | CS Server | KVSML Converter | IS Daemon | IS Particle Gen |
|----------|----------------|----------------------------|--------|-----------|----------------|-----------|----------------|
| Windows  | Windows 11    | MSVC 2022                  | O      | O         | N/A            | N/A       | N/A            |
| Mac      | macOS 14.4.1  | Apple clang 15.0.0         | O      | O         | N/A            | N/A       | N/A            |
| Linux    | Kubuntu 22.04 | g++ 11.4.0                 | O      | O         | O              | O         | O              |
| SGI8600  | Red Hat 7.8   | Intel Parallel, OpenMPI    | N/A    | O         | O              | O         | O              |

---

# System Requirements (OpenXR)

The VR functionality of this application has been verified in the following environment:

- OS: Windows 11  
- Compiler: MSVC 2022  
- Qt: 6.11.0  

Operation has been confirmed with the following HMDs:

- Meta Quest 2  
- Meta Quest 3  
- VIVE Pro  
- VIVE Focus 3  
- PICO 4  
