_requirements: hdf5 1.8.22, zlib_

We clone the git repository from [c4science](https://c4science.ch/diffusion/FUTILS/)
```
git clone https://c4science.ch/diffusion/FUTILS/futils.git
```
We have to modify the `Makefile `in `futils/src`. 
If `HDF5_ROOT` variable has not been defined during the [installation of HDF5](Installation/hdf5), one has to indicate the path to our hdf5 installation on line 35
```
HDF5=/usr/local/hdf5-1.8.22
```
(or we can add in the .bashrc a variable `HDF5_ROOT`)
and commenting on line 37
```
OPT = -O3 #-fast -Mvect=simd -Munroll -Mlarge_arrays
```
(if one uses `mpiifort`, the compiler must be changed too)
Then we can install :
```
cd futils/src 
make lib 
```
To install the library we create manually the directories
```
mkdir -p include/O
mkdir -p include/g
mkdir -p lib/O
mkdir -p lib/g
```
then we can
```
make install
```
You may want to continue the installation procedure to the [FM page](5. FM).