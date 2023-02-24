This is a tutorial to install gyacomo from a completly blank version of Debian (in particular, it is done on a WSL 2 version on Debian, runing on Windows 10)

#### Basic programming environnement

We install `gcc` and `make` :

* `sudo apt-get update`
* `sudo apt-get install build-essential`
* `sudo apt-get install manpages-dev`

And `gfortran`

* `sudo apt install gfortran`

#### MPI fortran installation

Following the [ETHZ tutorial](https://edu.itp.phys.ethz.ch/hs12/programming_techniques/openmpi.pdf), we create a temporary directory where to compile MPI.

We get MPI using

* `wget` `https://download.open-mpi.org/release/open-mpi/v4.1/openmpi-4.1.5.tar.gz`
* and extract using `tar -xvf \\\\\\\*.tar.gz`

We configure the installation to decide its location and make

* `./configure --prefix=$HOME/opt/openmpi`
* `make all` (<span dir="">\~</span>5min)
* `make install`

Once the installation is done, we add the path to openmp to the `PATH` variable using the `.bashrc`

* `echo "export PATH=\\\\\\\\$PATH:\\\\\\\\$HOME/opt/openmpi/bin" >> $HOME/.bashrc`
* `echo "export LD_LIBRARY_PATH=\\\\\\\\$LD_LIBRARY_PATH:\\\\\\\\$HOME/opt/openmpi/lib" \\\\\\\\ >> $HOME/.bashrc`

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

#### FFTW3-MPI

#### hdf5

#### zlib

#### futils
