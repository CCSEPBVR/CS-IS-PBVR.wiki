# Binaries

The client-side binaries of CS-IS-PBVR run on Windows, Mac, and Linux.  
The server-side binaries (server, filter, KVSML converter, and particle sampler) run on Windows, Mac, Linux, SGI8600 (supercomputer), Wisteria (The University of Tokyo supercomputer), Miyabi (The University of Tokyo supercomputer), and Fugaku.

The client-side binaries are parallelized using QThread.  
The server-side binaries are parallelized using OpenMP on Windows, Mac, and Linux, and massively parallelized using MPI + OpenMP on SGI8600, Wisteria, Miyabi, and Fugaku.

The program is implemented in C++.

---

## Download

Download from the following URL:
```
https://github.com/CCSEPBVR/CS-IS-PBVR/releases
```

Find the desired version from the list and download it from **Assets**.  
**(The latest version is recommended.)**

---

### Asset Structure

| File                          | Description              |
|-------------------------------|--------------------------|
| v3.x.x_Windows.zip            | For Windows              |
| v3.x.x_Windows_OPENXR.zip     | For Windows (OpenXR)     |
| v3.x.x_Mac.tar.gz             | For Mac                  |
| v3.x.x_Linux.tar.gz           | For Linux                |
| v3.x.x_SGI8600.tar.gz         | For SGI8600              |
| v3.x.x_Wisteria_Odyssey.tar.gz  | For Odyssey (Wisteria)  |
| v3.x.x_Wisteria_Aquarius.tar.gz | For Aquarius (Wisteria) |
| v3.x.x_Miyabi-C.tar.gz        | For Miyabi-C             |
| v3.x.x_Miyabi-G.tar.gz        | For Miyabi-G             |
| v3.x.x_FugakuPrePost.tar.gz   | For Fugaku pre/post nodes |
| v3.x.x_FugakuCalc.tar.gz      | For Fugaku compute nodes |

---

## Client

The client can be used by copying the load module for each environment into a directory included in the PATH.

The structure of the load modules is as follows:

| Platform       | Directory / Module Name                     |
|---------------|---------------------------------------------|
| Windows 64bit | v3.x.x_Windows_DESKTOP\pbvr_client          |
| Mac 64bit     | v3.x.x_Mac/pbvr_client                      |
| Linux 64bit   | v3.x.x_Linux/pbvr_client.app/AppRun         |

---

### Notes for Running the Client on Mac

If the message  
`"The app is damaged and cannot be opened. You should move it to the Trash."`  
appears, run the following command in the extracted directory:
```
cd v3.x.x_Mac
sudo xattr -rc
```


If it still cannot be opened, run:
```
cd v3.x.x_Mac
open pbvr_client.app
./pbvr_client.app/Contents/MacOS/pbvr_client
```

### Notes for Running the Client on Linux

If the screen appears completely black when running the client on Linux, set the following environment variables:

```
export QT_QPA_PLATFORM=xcb
export QSG_RHI_BACKEND=opengl
export QT_XCB_GL_INTEGRATION=xcb_egl
```

---

## Server

The server can be used by copying the load module for each environment into a directory included in the PATH.  
(**Note: Since v3.6.0, the daemon has been integrated into the server.**)

| Platform               | Parallelization | Directory / Module Name                |
|------------------------|----------------|----------------------------------------|
| Windows 64bit          | OpenMP         | v3.x.x_Windows_DESKTOP\pbvr_server    |
| Mac 64bit              | OpenMP         | v3.x.x_Mac/pbvr_server                |
| Linux 64bit            | OpenMP         | v3.x.x_Linux/pbvr_server              |
| SGI8600                | MPI+OpenMP     | v3.x.x_SGI8600/pbvr_server            |
| Wisteria (Odyssey)     | MPI+OpenMP     | v3.x.x_Wisteria_Odyssey/pbvr_server   |
| Wisteria (Aquarius)    | MPI+OpenMP     | v3.x.x_Wisteria_Aquarius/pbvr_server  |
| Miyabi-C               | MPI+OpenMP     | v3.x.x_Miyabi-C/pbvr_server           |
| Miyabi-G               | MPI+OpenMP     | v3.x.x_Miyabi-G/pbvr_server           |
| Fugaku pre/post nodes  | MPI+OpenMP     | v3.x.x_FugakuPrePost/pbvr_server      |
| Fugaku compute nodes   | MPI+OpenMP     | v3.x.x_FugakuPrePost/pbvr_server      |

---

## KVSML Converter

The converter can be used by copying the load module for each environment into a directory included in the PATH.

| Platform               | Parallelization | Directory / Module Name                |
|------------------------|----------------|----------------------------------------|
| Windows 64bit          | Serial         | v3.x.x_Windows_DESKTOP\kvsml-converter |
| Mac 64bit              | Serial         | v3.x.x_Mac/kvsml-converter             |
| Linux 64bit            | Serial         | v3.x.x_Linux/kvsml-converter           |
| SGI8600                | Serial         | v3.x.x_SGI8600/kvsml-converter         |
| Wisteria (Odyssey)     | Serial         | v3.x.x_Wisteria_Odyssey/kvsml-converter|
| Wisteria (Aquarius)    | Serial         | v3.x.x_Wisteria_Aquarius/kvsml-converter|
| Miyabi-C               | Serial         | v3.x.x_Miyabi-C/kvsml-converter        |
| Miyabi-G               | Serial         | v3.x.x_Miyabi-G/kvsml-converter        |
| Fugaku pre/post nodes  | Serial         | v3.x.x_FugakuPrePost/kvsml-converter   |
| Fugaku compute nodes   | Serial         | v3.x.x_FugakuPrePost/kvsml-converter   |

---

## Filter

The filter can be used by copying the load module for each environment into a directory included in the PATH.

| Platform               | Parallelization | Directory / Module Name                |
|------------------------|----------------|----------------------------------------|
| Windows 64bit          | OpenMP         | v3.x.x_Windows_DESKTOP\pbvr_filter    |
| Mac 64bit              | OpenMP         | v3.x.x_Mac/pbvr_filter                |
| Linux 64bit            | OpenMP         | v3.x.x_Linux/pbvr_filter              |
| SGI8600                | MPI+OpenMP     | v3.x.x_SGI8600/pbvr_filter            |
| Wisteria (Odyssey)     | MPI+OpenMP     | v3.x.x_Wisteria_Odyssey/pbvr_filter   |
| Wisteria (Aquarius)    | MPI+OpenMP     | v3.x.x_Wisteria_Aquarius/pbvr_filter  |
| Miyabi-C               | MPI+OpenMP     | v3.x.x_Miyabi-C/pbvr_filter           |
| Miyabi-G               | MPI+OpenMP     | v3.x.x_Miyabi-G/pbvr_filter           |
| Fugaku pre/post nodes  | MPI+OpenMP     | v3.x.x_FugakuPrePost/pbvr_filter      |
| Fugaku compute nodes   | MPI+OpenMP     | v3.x.x_FugakuPrePost/pbvr_filter      |

---

## Particle Sampler

The particle sampler can be used by copying the load module for each environment into a directory included in the PATH.

| Platform               | Parallelization | Directory / Module Name                                                        |
|------------------------|----------------|---------------------------------------------------------------------------------|
| SGI8600                | MPI+OpenMP     | v3.x.x_SGI8600/InSituLib/[struct or unstruct]/libInSituPBVR.a                  |
| Wisteria (Odyssey)     | MPI+OpenMP     | v3.x.x_Wisteria_Odyssey/InSituLib/[struct or unstruct]/libInSituPBVR.a         |
| Wisteria (Aquarius)    | MPI+OpenMP     | v3.x.x_Wisteria_Aquarius/InSituLib/[struct or unstruct]/libInSituPBVR.a        |
| Miyabi-C               | MPI+OpenMP     | v3.x.x_Miyabi-C/InSituLib/[struct or unstruct]/libInSituPBVR.a                 |
| Miyabi-G               | MPI+OpenMP     | v3.x.x_Miyabi-G/InSituLib/[struct or unstruct]/libInSituPBVR.a                 |
| Fugaku pre/post nodes  | MPI+OpenMP     | v3.x.x_FugakuPrePost/InSituLib/[struct or unstruct]/libInSituPBVR.a            |
| Fugaku compute nodes   | MPI+OpenMP     | v3.x.x_FugakuPrePost/InSituLib/[struct or unstruct]/libInSituPBVR.a            |

### Notes on Using the Server, KVSML Converter, Filter, and Particle Sampler on Supercomputers

Before running the binaries, load the compiler and MPI implementation used to build them.

The compiler and MPI implementation used for each supercomputer are listed below.

| System        | Compiler          | MPI                    |
|---------------|-------------------|------------------------|
| SGI8600       | intel/2024.2.0    | mpt/2.33               |
| Odyssey       | gcc-toolset/10    | fjmpi/1.2.42           |
| Aquarius      | intel/2024.0.0    | impi/2021.11.0         |
| Miyabi-C      | intel/2023.2.0    | impi/2021.10.0         |
| Miyabi-G      | gcc/11.4.1        | ompi/4.1.6             |
| Fugaku (pre)  | compiler/2025.3.2 | mpi/2021.17            |
| Fugaku (calc) | gcc@12.2.0        | fujitsu-mpi@head-gcc12 |
