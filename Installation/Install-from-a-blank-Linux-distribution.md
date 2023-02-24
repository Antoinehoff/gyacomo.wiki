This is a tutorial to install gyacomo from a completly blank version of Debian (in particular, it is done on a WSL 2 version on Debian, runing on Windows 10).
To compile GYACOMO, one needs:
1. A [basic programming environnement](Installation/basic programming environement) with a `mpif90 `compiler (or intel one) and `make`.
2. The [message passing interface](Installation/basic programming environement) MPI for fortran
3. The [zlib library](Installation/zlib)
4. The [HDF5 library](Installation/hdf5)
5. The [futils library](Installation/futils) 
(from this point one can already make some objects in `/gyacomo` by typing `make` up to `fourier_mod`)
6. The [FFTW3-MPI library](Installation/FFTW3 MPI)
7. Arbitrary precision library [FM](Installation/FM)