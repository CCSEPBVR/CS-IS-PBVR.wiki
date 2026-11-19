# Setting up Ensemble In-Situ Visualization
By coupling a dedicated sampler to an ensemble simulation, statistics of physical values computed by algebraic expressions can be visualized interactively.

For environment setup, see [Setting up In-Situ Visualization](InSituSetup_EN).

For client-side operations, see [Ensemble Transfer Function Editor](Ensemble_TransferFunctionEditor_EN).

## How to Integrate

In the simulation code, include kvs_wrapper.h and call the ensemble visualization function as follows.

```
#include "kvs_wrapper.h"
#include "kvs_wrapper_common.h"

    domain_parameters_unstruct dom // visualization domain

    float**        values;      // variable arrays [nvariables][nnodes]
    unsigned int*  connections; // connectivity
    float*         coords;      // coordinates
    int            ncells;      // number of cells
    int            nnodes;      // number of nodes
    int            nvariables;  // number of variables
    int            ens_num;     // number of ensemble members
    int            time_step;   // time step

...(simulation code)...

result = ensemble_generate_particles( time_step, ens_num, dom,
                       values, nvariables,
                       coords, nnodes,
                       connections, ncells, vismodule::VolumeObjectBase::CellType::Hexahedra /* change according to the cell type */ );
```

## Relationship between the Number of Ensemble Members and MPI Processes
The number of MPI processes must be a multiple of ens_num, and each group of ranks is assumed to handle one ensemble member.
In the function arguments, each rank passes the variable arrays of its own member to values, and the statistics are computed by MPI reduction across the members.

## Sample Code
The samples visualize statistics of the charge density distribution of hydrogen, varied for each member. To introduce differences among the members, the z-dependence of the distribution is varied per member.
As for the relationship between the number of members and the number of MPI processes, the samples are configured with one member per MPI process.

The sample codes for unstructured grid data and structured grid data are located in the ``Server/Example/C/s86_mpi_omp/ensemble`` directory.

| Data type       | Name                                                             |
|----------------|------------------------------------------------------------------|
| Structured grid     |  ens_Hydrogen_struct   |
| Unstructured grid   |  ens_Hydrogen_unstruct     |

### How to Compile

Both samples can be compiled in [the same environment used to build the Server](BuildLinux_EN#build-server) ([Build InSituLib](BuildLinux_EN#build-insitulib-required-when-building-cs-is-pbvrserverexample) is required). On success, a run binary is generated.

## Visualization Results of the Sample Code

### Average
<p align="center">
<img src="img/EnsInSitu/average.png" alt="average" width=60%>
</p>

Transfer function 
<p align="center">
<img src="img/EnsInSitu/etf_average_member.png" alt="ETF" width=30%>
</p>

| Category |  Function | Range Min | Range Max |
|----------|----------|-----------|-----------|
| Color(Opacity) Map | sqrt(q1*q2) | 0 | 122 |

### Variance
<p align="center">
<img src="img/EnsInSitu/variance.png" alt="variance" width=60%>
</p>


Transfer function 
<p align="center">
<img src="img/EnsInSitu/etf_variance.png" alt="ETF" width=30%>
</p>

| Category |  Function | Range Min | Range Max |
|----------|----------|-----------|-----------|
| Color(Opacity) Map | sqrt(q1*q2) | 0 | 255 |

### Coefficient of Variation
<p align="center">
<img src="img/EnsInSitu/cov.png" alt="coefficient of variation" width=60%>
</p>

Transfer function 
<p align="center">
<img src="img/EnsInSitu/etf_cov.png" alt="ETF" width=30%>
</p> 

| Category |  Function | Range Min | Range Max |
|----------|----------|-----------|-----------|
| Color(Opacity) Map | sqrt(q1*q2) | 0 | 255 |

### Distribution of Each Member
The following images show the members with id 0 to 3.

The visualization parameters, common to all members, are as follows.

Visualization parameters for each member
<p align="center">
<img src="img/EnsInSitu/etf_average_member.png" alt="ETF" width=40%>
</p>


| Category |  Function | Range Min | Range Max |
|----------|----------|-----------|-----------|
| Color(Opacity) Map | sqrt(q1*q2) | 0 | 122 |


Member id = 0
<p align="center">
<img src="img/EnsInSitu/ens0.png" alt="member 0" width=60%>
</p>


Member id = 1
<p align="center">
<img src="img/EnsInSitu/ens1.png" alt="member 1" width=60%>
</p>


Member id = 2
<p align="center">
<img src="img/EnsInSitu/ens2.png" alt="member 2" width=60%>
</p>


Member id = 3
<p align="center">
<img src="img/EnsInSitu/ens3.png" alt="member 3" width=60%>
</p>
