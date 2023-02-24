This is a tutorial to install gyacomo from a completly blank version of Debian (in particular, it is done on a WSL 2 version on Debian, runing on Windows 10)

#### Basic programming environnement

We need `gcc` and `make` :

1. `sudo apt-get update`
2. `sudo apt-get install build-essential`
3. `sudo apt-get install manpages-dev`

And gfortran 

<pre>

sudo apt install gfortran

</pre>

#### MPI fortran installation

Following the [ETHZ tutorial](https://edu.itp.phys.ethz.ch/hs12/programming_techniques/openmpi.pdf), we create a temporary directory 