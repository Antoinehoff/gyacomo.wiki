# Installation of gyacomo

This is a tutorial to install Gyacomo either with intel compiler or GNU.

**For spcpc machines:** You can find a complete tutorial for installing gyacomo on a spcpcXXX machine (intel compiler) [here](Installation-tutorial-for-SPC-medusa-PC).

**For MacOS:** Use [HomeBrew](https://brew.sh/) to install the GNU compilers, `open-mpi` and `wget`. For the other libraries, you can simply follow the tutorial as for a GNU installation below. You will have to remove the `-wl,--start-group` and `-wl,--end-group` commands in `gyacomo/local/make.inc`. (This has been tested on a M2 Ventura 13.3)

## Installation on a blank linux distribution with GNU
We present in the following tutorial the installation on a blank version of Debian (in particular, it is done on a WSL 2 version on Debian, running on Windows 10).

### Required environment

To compile Gyacomo, one needs:

1. A basic programming environnement (GNU or Intel) with a [MPI fortran compiler](1.%20Fortran%20MPI).
2. The [zlib library](2.%20zlib)
3. The [HDF5 library](3.%20hdf5)
4. The [futils library](4.%20futils) (from this point one can already make some objects in `/gyacomo` by typing `make` up to `fourier_mod`)
5. The [FFTW3-MPI library](5.%20FFTW3%20MPI)
5. The arbitrary precision library [FM](6.%20FM)
7. (optional) The [Lapack and BLAS libraries](7.%20Lapack%20and%20BLAS)

Now we have to make sure that /gyacomo/local/dirs.inc points toward the correct folder for our different libraries. In this example the `dirs.inc` should look like

<details>
<summary>Click to expand</summary>

```plaintext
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

Different compilation options are present in the `Makefile`. The standard one is a double precision mpif90 (intel) compilation which is used when typing `make`.
One can use the `make sp` to make a single precision version. If we are using a GNU compiler, the `make gfdp` and `make `gfsp` commands will create a gfortran version in double and single precision, respectively.
One can also make debug versions with `make debug` (intel) and `make gdebug` (GNU). Other compilations possibilities are available in the Makefile but are not detailed here.

Once the compilation is done, e.g. with `make`, the resulting binary is located in `/bin/gyacomo23_dp`.

## First run

One can test now the compilation by following the [run tutorial](Running-Gyacomo-tutorial). You can also check the [2D Z-pinch testcase](Test Cases/2D test case).