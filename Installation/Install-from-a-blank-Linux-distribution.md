This is a tutorial to install gyacomo from a completly blank version of Debian (in particular, it is done on a WSL 2 version on Debian, runing on Windows 10)

#### Basic programming environnement

We install `gcc` and `make` :

```
sudo apt-get update
sudo apt-get install build-essential
sudo apt-get install manpages-dev
```

And `gfortran`

```
sudo apt install gfortran
```

#### MPI fortran installation

Following the [ETHZ tutorial](https://edu.itp.phys.ethz.ch/hs12/programming_techniques/openmpi.pdf), we create a temporary directory where to compile MPI.

We get MPI using

```
wget https://download.open-mpi.org/release/open-mpi/v4.1/openmpi-4.1.5.tar.gz
tar -xvf openmpi-4.1.5.tar.gz
```

We configure the installation to decide its location and make (5min)

```
./configure --prefix=$HOME/opt/openmpi
make all
make install
```

Once the installation is done, we add the path to openmp to the `PATH` variable using the `.bashrc`

```
echo "export PATH=$PATH:$HOME/opt/openmpi/bin" >> $HOME/.bashrc
echo "export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/opt/openmpi/lib" >>$HOME/.bashrc
```

To test the MPI installation, we compile a `mpi_hello_world.c` using `mpif90 mpi_hello_world.c -o mpi_hello_world`.

<details>
<summary>

`mpi_hello_world.c`

</summary>

```
#include <mpi.h>
#include <stdio.h>
int main(int argc, char** argv) {
    // Initialize the MPI environment
    MPI_Init(NULL, NULL);
    // Get the number of processes
    int world_size;
    MPI_Comm_size(MPI_COMM_WORLD, &world_size);
    // Get the rank of the process
    int world_rank;
    MPI_Comm_rank(MPI_COMM_WORLD, &world_rank);
    // Get the name of the processor
    char processor_name[MPI_MAX_PROCESSOR_NAME];
    int name_len;
    MPI_Get_processor_name(processor_name, &name_len);
    // Print off a hello world message
    printf("Hello world from processor %s, rank %d out of %d processors\n",
           processor_name, world_rank, world_size);
    // Finalize the MPI environment.
    MPI_Finalize();
}
```

</details>

and then running the executable as mpirun -np 4 mpi_hello_world

<details>
<summary>

`mpirun -np 4 mpi_hello_world`

</summary>

```
Hello world from processor Monolith, rank 0 out of 4 processors
Hello world from processor Monolith, rank 1 out of 4 processors
Hello world from processor Monolith, rank 2 out of 4 processors
Hello world from processor Monolith, rank 3 out of 4 processors
```

</details>

## Libraries

The following libraries are installed locally in the `$HOME/lib` folder.

#### hdf5

We download the hdf5 1.14.0 version on the [HDF website](https://www.hdfgroup.org/downloads/hdf5/source-code/) and unzip the archive in `/lib`. Now we follow the instructions given in the `futils` documentation, i.e. the command lines

```
export F9X=mpif90
export CC=mpicc
VERSION=1.12.0
PREFIX=$HOME/lib/hdf5-$VERSION
./configure --prefix=$PREFIX --enable-fortran --enable-parallel --disable-shared 2>&1 | tee configure.log
```

<details>
<summary>At the end of the configuration, one should get</summary>

```
Features:
---------
                     Parallel HDF5: yes
  Parallel Filtered Dataset Writes: yes
                Large Parallel I/O: yes
                High-level library: yes
Dimension scales w/ new references: no
                  Build HDF5 Tests: yes
                  Build HDF5 Tools: yes
                   Build GIF Tools: no
                      Threadsafety: no
               Default API mapping: v114
    With deprecated public symbols: yes
            I/O filters (external):
                     Map (H5M) API: no
                        Direct VFD: no
                        Mirror VFD: no
                     Subfiling VFD: no
                (Read-Only) S3 VFD: no
              (Read-Only) HDFS VFD: no
    Packages w/ extra debug output: none
                       API tracing: no
              Using memory checker: no
            Function stack tracing: no
                  Use file locking: best-effort
         Strict file format checks: no
      Optimization instrumentation: no
```

</details>

 Then we can make the library
```
make 2>&1 | tee make.log 
make install 2>&1 | tee -a make.log

```

#### zlib
We download the library from [zlib.net](https://www.zlib.net/)
```

wget https://zlib.net/zlib-1.2.13.tar.gz tar -xvf zlib-1.2.13.tar.gz cd zlib-1.2.13 ./configure make

```

#### futils (requirements: hdf5, zlib)
We clone the git repository from [c4science](https://c4science.ch/diffusion/FUTILS/)
```

git clone https://c4science.ch/diffusion/FUTILS/futils.git

```
We have to modify the `Makefile `in `futils/src` by indicating the path to our hdf5 installation on line 35
```

HDF5=$HOME/lib/hdf5-1.14.0

```
(or we can add in the .bashrc a variable `HDF5_ROOT`)
and commenting on line 37
```

OPT = -O3 #-fast -Mvect=simd -Munroll -Mlarge_arrays

```
(if one uses `mpiifort`, the compiler must be changed too)
Then we can install :
```
cd futils/src make lib make install
/home/ahoffmann/lib/hdf5-1.14.0
```

#### FFTW3-MPI (requirements: mpi)