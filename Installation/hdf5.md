_Requires [zlib](Installation/zlib)_
We download the hdf5 ~~1.14.0 version on the [HDF website](https://www.hdfgroup.org/downloads/hdf5/source-code/)~~
1.8.22 version on the [HDF website](https://portal.hdfgroup.org/display/support/HDF5+1.8.22#files) and unzip the archive in `/lib`. 
```
wget https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.8/hdf5-1.8.22/src/hdf5-1.8.22.tar.gz
tar -xvf hdf5-1.8.22.tar.gz
```
Now we follow the instructions given in the `futils` documentation, i.e. the command lines

```
export F9X=mpif90
export CC=mpicc
./configure --prefix=/usr/local/hdf5-1.8.22 --enable-fortran --enable-parallel --disable-shared 2>&1 | tee configure.log
make
make check
sudo make install
make check-install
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
               Default API mapping: v110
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
To help in the [`futils` installation](Installation/futils) we define the variable `HDF5_ROOT` by adding a line in the `.bashrc` :
```
export HDF5_ROOT=/usr/local/hdf5-1.8.22
```