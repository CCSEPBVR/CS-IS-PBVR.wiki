# Server
The server reads subvolume files output by the filter and generates visualization particle data used by the PBVR method.
The visualization particle data is sent to the client program through socket communication.

## How to Start
The server program supports batch mode, which processes only particle data in batch jobs on a supercomputer, and client-server mode, which connects a socket-communicating server and client and generates particle data interactively.
Standalone processing on a PC or workstation is achieved by starting both the client program and the server program on the same machine in client-server mode.
The server startup method is shown below.

```
(Startup method with MPI + OpenMP. Enter the process parallel count as N. The port number is optional; the default is 60000.)
$ mpirun -n N pbvr_server [port number]    *1, *2

(Startup method with OpenMP only)
$ pbvr_server [port number]
```

*1. The MPI + OpenMP version of the server runs in a master-worker model. To run with parallel count N, specify N worker processes plus one master process, for a total of N+1.  
*2. In both startup methods, specify the number of OpenMP threads with the `OMP_NUM_THREADS` environment variable.  
On Windows, start the server by running the command from the MSVC x64 Native Tools command prompt.

```
(Server startup. The port number is optional; the default is 60000.)
Windows> pbvr_server.exe [port number]
```

For socket communication between the remote PC and the user PC, and for how to start the client, see [Client Program](./Client_EN).
