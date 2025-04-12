The installation is the same as the [GNU one](Installation-using-GNU). Here is the module list when Gyacomo was tested on perlmutter:

```
Currently Loaded Modules:
  1) craype-x86-milan                                7) cpe/24.07             13) cray-libsci/24.07.0
  2) libfabric/1.20.1                                8) gpu/1.0               14) PrgEnv-gnu/8.5.0      (prgenv)
  3) craype-network-ofi                              9) sqs/2.0               15) craype-accel-nvidia80 (cpe)
  4) xpmem/2.9.6-1.1_20240510205610__g087dc11fc19d  10) darshan/default       16) cray-mpich/8.1.28     (mpi)
  5) gcc-native/13.2                                11) craype/2.7.32    (c)  17) cudatoolkit/12.4      (g)
  6) perftools-base/24.07.0                         12) cray-dsmml/0.3.0      18) nccl/2.18.3-cu12      (g)

  Where:
   g:       built for GPU
   mpi:     MPI Providers
   cpe:     Cray Programming Environment Modules
   prgenv:  Programming Environment Modules
   c:       Compiler
```