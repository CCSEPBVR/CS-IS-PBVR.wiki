# Package Managers
## Introduction
CS-PBVR supports the apt/dnf(yum), Homebrew, and Spack package managers. This page explains how to install CS-PBVR with apt/dnf(yum), Homebrew, and Spack. **Since yum was replaced by dnf starting with RHEL (Red Hat Enterprise Linux) 8, the following explanations refer to dnf(yum) as dnf.**

## Installation Using apt/dnf (CS-PBVR)
CS-PBVR can be installed on Linux with the apt/dnf package management systems. apt can be used on Debian-based distributions such as Ubuntu, Kubuntu, and Debian. dnf can be used on RHEL-based distributions such as AlmaLinux, CentOS, and Rocky Linux. The packages are built with glibc 2.28. They cannot run on versions older than glibc 2.28. You can check the glibc version with the following command.
```
ldd --version
```
The apt package was built on Ubuntu 20.04. The dnf package was built on AlmaLinux 8. Both packages were built for the x86_64 (amd64) architecture.

### Installation and Uninstallation with apt
Create `/etc/apt/sources.list.d/pbvr.list`, paste the following text into it, save it, and add the repository.
```
deb [arch=amd64 trusted=yes] https://ccsepbvr.github.io/apt-yum-pbvr/apt stable main
```
Update the package list with the following command.
```
sudo apt update # Update the package list
```
Install with the following command.
```
sudo apt install -y pbvr
```
Uninstall with the following commands.
```
sudo apt purge pbvr
sudo apt autoremove # Includes dependent packages
```
Remove the added repository with the following commands.
```
sudo rm /etc/apt/sources.list.d/pbvr.list
sudo apt update
```

### Installation and Uninstallation with dnf
Create `/etc/yum.repos.d/pbvr.repo`, paste the following text into it, and save it.
```
[pbvr-repo]
name=pbvr
baseurl=https://ccsepbvr.github.io/apt-yum-pbvr/yum
enabled=1
gpgcheck=0
```
Update the package list with the following command.
```
sudo dnf makecache
```
Install with either of the following commands.
```
sudo yum install -y pbvr
sudo dnf install -y pbvr
```
Uninstall with the following commands.
```
sudo dnf remove pbvr
sudo dnf autoremove # Includes dependent packages
```
Remove the added repository with the following commands.
```
sudo rm /etc/yum.repos.d/pbvr.repo
sudo dnf clean all
sudo dnf makecache
```

### How to Run
The following commands become available. For how to use the server, client, and filter programs, see [here](Tutorial_EN). For how to use the KVSML converter, see [here](KVSMLConverter_EN). Sample data is available [here](https://github.com/CCSEPBVR/CS-IS-PBVR/releases/tag/SampleData).
```
pbvr_server     # Server program
pbvr_client     # Client program
pbvr_filter     # Filter program
kvsml-converter # KVSML converter
```

## Installation Using Homebrew (CS-PBVR)
CS-PBVR can be installed with Homebrew, a package management tool available on macOS and Linux. The package is created using the Homebrew Tap feature and is not an official Homebrew package. Homebrew defines [requirements](https://docs.brew.sh/Installation). It also defines [Support Tiers](https://docs.brew.sh/Support-Tiers), and Tier 1 is supported.

### Installation
Run the following commands to install. Select either the standard version or the extended file format version. The extended file format version can visualize sample data without using the filter program or the KVSML converter. When handling large-scale data, using the filter program and KVSML converter to convert the data to KVSML format before visualization is recommended.
```
brew tap ccsepbvr/pbvr
brew install pbvr # Standard version
brew install pbvr-extended-fileformat # Extended file format version
```

### How to Run
The following commands become available. For how to use the server, client, and filter programs, see [here](Tutorial_EN). For how to use the KVSML converter, see [here](KVSMLConverter_EN). Sample data is available [here](https://github.com/CCSEPBVR/CS-IS-PBVR/releases/tag/SampleData).
```
pbvr_server     # Server program
pbvr_client     # Client program
pbvr_filter     # Filter program
kvsml-converter # KVSML converter
```

## Installation Using Spack (CS-PBVR)
CS-PBVR can be installed with Spack, a package management tool used in HPC environments. Spack provides a feature for adding repositories, and CS-PBVR can be installed by adding the original repository.

### Verified Supercomputers
Installation has been confirmed on the following supercomputers.
- SGI8600 (JAEA)
- Wisteria (The University of Tokyo)
- Miyabi (The University of Tokyo)
- Fugaku (RIKEN)

### Installation
The official Spack installation method is as follows.
```
git clone https://github.com/CCSEPBVR/spack-pbvr.git # Clone the repository
spack repo add /path/to/spack-pbvr/repos/spack_repo/pbvr # Add the repository to Spack
spack install pbvr # Install the package
```

### Runtime Notes
This package obtains binaries published in GitHub Releases and copies them to the specified location. Therefore, when running the binaries, the compiler and MPI used at build time must be loaded.<br>
The compiler and MPI used on each supercomputer are as follows.

| System        | Compiler          | MPI                     |
|---------------|-------------------|-------------------------|
| SGI8600       | intel/2024.2.0    | mpt/2.29                |
| Odyssey       | gcc-toolset/10    | fjmpi/1.2.41            |
| Aquarius      | intel/2024.0.0    | impi/2021.11.0          |
| Miyabi-C      | intel/2023.2.0    | impi/2021.10.0          |
| Miyabi-G      | gcc/11.4.1        | ompi/4.1.6              |
| Fugaku(pre)   | compiler/2025.3.0 | mpi/2021.1.17           |
| Fugaku(calc)  | gcc@12.2.0        | fujitsu-mpi@head-gcc12  |

On Fugaku pre/post nodes, run the script to load modules. On compute nodes, load the Spack package. Details about how to load the compiler and MPI on Fugaku are described in the manual provided by RIKEN.

### How to Run
Run with the following commands. For how to use the server and filter programs, see [here](Tutorial_EN). For how to use the KVSML converter, see [here](KVSMLConverter_EN). Sample data is available [here](https://github.com/CCSEPBVR/CS-IS-PBVR/releases/tag/SampleData).
```
pbvr_server     # Server program
pbvr_filter     # Filter program
kvsml-converter # KVSML converter
```
