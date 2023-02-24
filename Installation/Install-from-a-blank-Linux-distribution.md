_Warning : this installation does not work entirely, the code compile but nonlinear simulations gives linear results (problem with FFTW library that outputs 0). Moreover, the output does not work when using MPI (futils+mpi)_

This is a tutorial to install gyacomo from a completly blank version of Debian (in particular, it is done on a WSL 2 version on Debian, runing on Windows 10). To compile GYACOMO, one needs:

1. A [basic programming environnement](Installation/basic%20programming%20environement) with a `mpif90` compiler (or intel one) and `make`.
2. The [message passing interface](Installation/basic%20programming%20environement) MPI for fortran
3. The [zlib library](Installation/zlib)
4. The [HDF5 library](Installation/hdf5)
5. The [futils library](Installation/futils) (from this point one can already make some objects in `/gyacomo` by typing `make` up to `fourier_mod`)
6. The [FFTW3-MPI library](Installation/FFTW3%20MPI)
7. Arbitrary precision library [FM](Installation/FM)

Now we have to make sure that /gyacomo/local/dirs.inc points toward the correct folder for our different libraries. In this example the `dirs.inc` should look like
<details>
<summary>Click to expand</summary>

```
#Local code, binaries, pputils library
PREFIX   = $(HOME)/gyacomo
SRCDIR   = $(PREFIX)/src
BINDIR   = $(PREFIX)/bin
OBJDIR   = $(PREFIX)/obj
LIBDIR   = $(PREFIX)/lib
MODDIR   = $(PREFIX)/mod

HDF5_LIB   = $(HDF5_ROOT)/lib
HDF5FTN_LIB = $(HDF5_ROOT)/fortran/lib
FMDIR       = $(HOME)/lib/FM
FFTW3DIR    = $(HOME)/lib/fftw-3.3.10
FUTILS_DIR = $(HOME)/lib/futils/src
```

</details>

#### Compilation of gyacomo
The compilation flags must be set correctly in order to use the mpif90 compiler
```
F90 = mpif90
all: F90FLAGS = -std=legacy -ffree-line-length-0 -O3
```
we can now compile `gyacomo` using
```
make
```
the resulting binary is located in `/bin/gyacomo`.
One can clean the .mod file with
```
mv *.mod mod
```

