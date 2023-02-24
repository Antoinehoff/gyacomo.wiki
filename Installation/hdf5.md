We download the hdf5 1.14.0 version on the [HDF website](https://www.hdfgroup.org/downloads/hdf5/source-code/) and unzip the archive in `/lib`. Now we follow the instructions given in the `futils` documentation, i.e. the command lines

```
export F9X=mpif90
export CC=mpicc
VERSION=1.14.0
PREFIX=$HOME/lib/hdf5-$VERSION
./configure --prefix=$PREFIX --with-default-api-version=v110 --enable-fortran --enable-parallel --disable-shared 2>&1 | tee configure.log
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
sudo make 2>&1 | tee make.log 
sudo make install 2>&1 | tee -a make.log

```
with the sudo command to allow writing in the /usr/