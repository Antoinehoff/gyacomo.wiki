_Warning : in this installation the output does not work when using MPI (futils+mpi) currently debugging it.._

This is a tutorial to install gyacomo from a completly blank version of Debian (in particular, it is done on a WSL 2 version on Debian, runing on Windows 10). 

#### Required environement
To compile GYACOMO, one needs:
1. A basic programming environnement with a [1. MPI fortran compiler](Installation/Fortran MPI).
2. The [zlib library](Installation/2. zlib)
3. The [HDF5 library](Installation/3. hdf5)
4. The [futils library](Installation/4. futils) (from this point one can already make some objects in `/gyacomo` by typing `make` up to `fourier_mod`)
5. The arbitrary precision library [FM](Installation/5. FM)
6. The [FFTW3-MPI library](Installation/6. FFTW3 MPI)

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

