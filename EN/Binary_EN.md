# Binaries
The GUI programs and server-side programs that constitute CS-IS-PBVR run on Windows, Mac, and Linux environments, and sequential as well as OpenMP-parallelized binaries are provided. In addition, highly parallelized binaries using MPI + OpenMP are available for the SGI8600 and Fugaku supercomputers.

* If the message ".app is damaged and cannot be opened. You should move it to the Trash." appears on Mac
    
    Please execute the following commands in the root directory of the extracted folder:
    ```
    cd v3.X.X_Mac
    sudo xattr -rc
    ```

# CS-IS Common
## Client
The client program load module is parallelized using QThread.  
It can be used by copying the load module for each environment to an appropriate directory included in your PATH.  
The load module configuration is as follows:

| Platform        | Load Module Name        |
|----------------|-------------------------|
| Windows 64bit | pbvr_client_win         |
| Mac 64bit     | pbvr_client_mac         |
| Linux 64bit   | pbvr_client_linux       |

## Server
The server program is implemented in C++ and is available in a sequential version, an OpenMP version for thread-level parallelization, and an MPI + OpenMP version for massively parallel processing.  
It can be used by copying the load module for each environment to an appropriate directory included in your PATH.  
The load module configuration is as follows:

| Platform       | Parallelization | Load Module Name              |
|---------------|----------------|-------------------------------|
| Windows 64bit | Sequential     | pbvr_server_win               |
|               | OpenMP         | pbvr_server_omp_win           |
| Mac 64bit     | Sequential     | pbvr_server_mac               |
|               | OpenMP         | pbvr_server_mac_omp           |
| Linux 64bit   | Sequential     | pbvr_server_linux             |
|               | OpenMP         | pbvr_server_linux_omp         |
| SGI8600※1     | MPI+OpenMP     | pbvr_server_s86_mpi_omp       |
| Fugaku        | MPI+OpenMP     | pbvr_server_fugaku_mpi_omp    |

※1. Load modules for supercomputers are intended for compute nodes only.  
For login nodes or post-processing nodes consisting of Linux servers, use the Linux load module.

# CS
## KVSML Converter
A sequential version of the KVSML converter load module is provided.  
It can be used by copying the load module for each environment to an appropriate directory included in your PATH.  
On the SGI8600 login node, the Linux load module can be used.  
The load module configuration is as follows (v.X.X.X indicates the version):

| Platform        | Parallelization | Directory Name / Load Module Name           |
|----------------|----------------|---------------------------------------------|
| Windows 64bit | Sequential     | v.x.x.x_Windows_DESKTOP/kvsml-converter     |
| Mac 64bit     | Sequential     | v.x.x.x_Mac/kvsml-converter                 |
| Linux 64bit   | Sequential     | v.x.x.x_Linux/kvsml-converter               |

## Filter
The filter program load modules are available in a sequential version, an OpenMP version for thread-level parallelization, and an MPI + OpenMP version for massively parallel processing.  
It can be used by copying the load module for each environment to an appropriate directory included in your PATH.  
The load module configuration is as follows:

| Platform        | Parallelization | Load Module Name            |
|----------------|----------------|-----------------------------|
| Windows 64bit | Sequential     | pbvr_filter_win             |
|               | OpenMP         | pbvr_filter_omp_win         |
| Mac 64bit     | Sequential     | pbvr_filter_mac             |
|               | OpenMP         | pbvr_filter_mac_omp         |
| Linux 64bit   | Sequential     | pbvr_filter_linux           |
|               | OpenMP         | pbvr_filter_linux_omp       |
| SGI8600 ※1    | MPI+OpenMP     | pbvr_filter_s86_mpi_omp     |
| Fugaku        | MPI+OpenMP     | pbvr_filter_fugaku_mpi_omp  |

※1. Load modules for supercomputers are intended for compute nodes only.  
For login nodes or post-processing nodes consisting of Linux servers, use the Linux load module.

# IS
<!-- FIXME: Is an explanation of the daemon necessary? Original text -->
<!-- 
## Daemon
The daemon program is implemented in C++ and an OpenMP version for parallel processing is provided.  
It can be used by copying the load module for each environment to an appropriate directory included in your PATH.  
The load module configuration is as follows:

| Platform | Parallelization | Load Module Name       |
|----------|----------------|------------------------|
| SGI8600  | OpenMP        | pbvr_daemon_s86        |
| Fugaku   | OpenMP        | pbvr_daemon_fugaku     |
-->

## Particle Sampler
The particle sampler is implemented in C++ and an MPI + OpenMP version for massively parallel processing is provided.  
It can be used by copying the load module for each environment to an appropriate directory included in your PATH.

| Platform | Parallelization | Load Module Name        |
|----------|----------------|--------------------------|
| SGI8600  | MPI+OpenMP     | pbvr_sampler_s86         |
| Fugaku   | MPI+OpenMP     | pbvr_sampler_fugaku      |