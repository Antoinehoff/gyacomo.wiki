After having installed `MPI`, one can install the FFTW3-MPI library with the following procedure.
Download the tar.gz from the [FFTW website](http://www.fftw.org/download.html) and unzip it
```
wget http://www.fftw.org/fftw-3.3.10.tar.gz
tar -xvf fftw-3.3.10.tar.gz
cd fftw-3.3.10
```
Then we configure, making sure that the MPI version is enabled, and make
```
./configure --enable-mpi --prefix=/home/ahoffmann/lib/fftw-3.3.10
make
```
We install it with sudo command to be sure it can access /usr
```
sudo make install
```
and this is it?

