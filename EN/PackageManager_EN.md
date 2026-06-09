# Package Managers

## Introduction
CS-PBVR supports the package managers apt/dnf(yum), Homebrew, and Spack. This document explains how to install CS-PBVR using apt/dnf(yum), Homebrew, and Spack. **Since yum was replaced by dnf starting from RHEL (Red Hat Enterprise Linux) 8, the following explanations use the notation dnf(yum) as simply dnf.**

## Installation Using apt/dnf (CS-PBVR)
CS-PBVR can be installed using the Linux package management systems apt/dnf. apt can be used on Debian-based distributions (Ubuntu, Kubuntu, Debian, etc.). dnf can be used on RHEL-based distributions (AlmaLinux, CentOS, Rocky Linux, etc.). The packages are built with glibc 2.28. They cannot run on versions older than glibc 2.28. You can check the glibc version with the following command:

```bash
ldd --version
```

The OS used to build the apt package is Ubuntu 20.04. The OS used to build the dnf package is AlmaLinux 8. The architecture used to build both packages is x86_64 (amd64).

### Installation / Uninstallation with apt
Create a new file `/etc/apt/sources.list.d/pbvr.list`, paste the following text into it, and save it to add the repository.

```bash
deb [arch=amd64 trusted=yes] https://ccsepbvr.github.io/apt-yum-pbvr/apt stable main
```

Update the package list with the following command.

```bash
sudo apt update # Update package list
```

Install with the following command.

```bash
sudo apt install -y pbvr
```

Uninstall with the following commands.

```bash
sudo apt purge pbvr
sudo apt autoremove # Remove dependent packages as well
```

Remove the added repository with the following commands.

```bash
sudo rm /etc/apt/sources.list.d/pbvr.list
sudo apt update
```

### Installation / Uninstallation with dnf
Create a new file `/etc/yum.repos.d/pbvr.repo`, paste the following text into it, and save it.

```bash
[pbvr-repo]
name=pbvr
baseurl=https://ccsepbvr.github.io/apt-yum-pbvr/yum
enabled=1
gpgcheck=0
```

Update the package list with the following command.

```bash
sudo dnf makecache
```

Install with either of the following commands.

```bash
sudo yum install -y pbvr
sudo dnf install -y pbvr
```

Uninstall with the following commands.

```bash
sudo dnf remove pbvr
sudo dnf autoremove # Remove dependent packages as well
```

Remove the added repository with the following commands.

```bash
sudo rm /etc/yum.repos.d/pbvr.repo
sudo dnf clean all
sudo dnf makecache
```

### How to Run
The following commands become available. For how to use the server, client, and filter programs, see [here](Tutorial_JP). For how to use the KVSML converter, see [here](KVSMLConverter_JP). Sample data is available [here](https://github.com/CCSEPBVR/CS-IS-PBVR/releases/tag/SampleData).

```bash
pbvr_server     # Server program
pbvr_client     # Client program
pbvr_filter     # Filter program
kvsml-converter # KVSML converter
```

## Installation Using Homebrew (CS-PBVR)
CS-PBVR can be installed using Homebrew, a package management tool available on macOS and Linux. The package is provided using Homebrew’s Tap feature and is not an official package. Homebrew has its own [requirements](https://docs.brew.sh/Installation). It also defines [Support Tiers](https://docs.brew.sh/Support-Tiers), and Tier 1 is supported.

### Installation
Run the following commands to install. Choose either the standard version or the extended file format version. The extended file format version allows visualization of sample data without using the filter program or KVSML converter. For handling large-scale data, it is recommended to use the filter program and KVSML converter to convert the data into KVSML format before visualization.

```bash
brew tap ccsepbvr/pbvr
brew install pbvr # Standard version
brew install pbvr-extended-fileformat # Extended file format version
```

### How to Run
The following commands become available. For how to use the server, client, and filter programs, see [here](Tutorial_JP). For how to use the KVSML converter, see [here](KVSMLConverter_JP). Sample data is available [here](https://github.com/CCSEPBVR/CS-IS-PBVR/releases/tag/SampleData).

```bash
pbvr_server     # Server program
pbvr_client     # Client program
pbvr_filter     # Filter program
kvsml-converter # KVSML converter
```

## Installation Using Spack (CS-PBVR)
CS-PBVR can be installed using Spack, a package management tool for HPC environments. Spack supports adding external repositories, and by adding a custom repository, CS-PBVR can be installed.

### Verified Supercomputers
Installation has been confirmed on the following supercomputers.

- SGI8600 (JAEA)
- Wisteria (University of Tokyo)
- Miyabi (University of Tokyo)
- Fugaku (RIKEN)

### Installation
The installation procedure using the official Spack is as follows.

```bash
git clone https://github.com/CCSEPBVR/spack-pbvr.git # Clone repository
spack repo add /path/to/spack-pbvr/repos/spack_repo/pbvr # Add repository to Spack
spack install pbvr %gcc@X.X.X # Install with specified compiler version
```

### Installation Options
Options can be configured during installation. All options are enabled by default.

- client: Build the client program
- mpi: Enable MPI parallelization
- extended_fileformat: Enable extended file format support (VTK) and build the KVSML converter

Examples of option settings are shown below.

```bash
spack install pbvr +client +mpi +extended_fileformat %gcc@X.X.X # Enable all (default)
spack install pbvr ~client ~mpi ~extended_fileformat %gcc@X.X.X # Disable all
```

When extended file format support (VTK) is enabled, sample data can be visualized without using the filter program or KVSML converter. For handling large-scale data, it is recommended to use the filter program and KVSML converter to convert the data into KVSML format before visualization.

Some options are not available on certain verified supercomputers. On Odyssey (Wisteria) and Fugaku compute nodes, which use ARM architecture, installing VTK and Qt takes a very long time and requires changes to the Spack configuration to resolve installation errors. Therefore, installation was judged to be impractical. The correspondence between supercomputers and available options is shown below.

<table>
  <tr style="text-align: center;">
    <th rowspan="2"></th>
    <th rowspan="2">SGI8600</th>
    <th colspan="2" style="text-align: center;">Wisteria</th>
    <th colspan="2">Miyabi</th>
    <th colspan="2" style="text-align: center;">Fugaku</th>
  </tr>
  <tr>
    <th>Odyssey</th>
    <th>Aquarius</th>
    <th>C</th>
    <th>G</th>
    <th>Prepost</th>
    <th>Compute</th>
  </tr>
  <tr style="text-align: center;">
    <td>client</td>
    <td>○</td>
    <td>×</td>
    <td>○</td>
    <td>○</td>
    <td>○</td>
    <td>○</td>
    <td>×</td>
  </tr>
  <tr style="text-align: center;">
    <td>mpi</td>
    <td>○</td>
    <td>○</td>
    <td>○</td>
    <td>○</td>
    <td>○</td>
    <td>○</td>
    <td>○</td>
  </tr>
  <tr style="text-align: center;">
    <td>extended_fileformat</td>
    <td>○</td>
    <td>×</td>
    <td>○</td>
    <td>○</td>
    <td>○</td>
    <td>○</td>
    <td>×</td>
  </tr>
</table>

### How to Run
Run with the following commands. For how to use the server, client, and filter programs, see [here](Tutorial_JP). For how to use the KVSML converter, see [here](KVSMLConverter_JP). Sample data is available [here](https://github.com/CCSEPBVR/CS-IS-PBVR/releases/tag/SampleData).

```bash
pbvr_server     # Server program
pbvr_client     # Client program (+client)
pbvr_filter     # Filter program
kvsml-converter # KVSML converter (+extended_fileformat)
```