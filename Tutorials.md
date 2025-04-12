## Installation tutorials

### Intel compiler (tested on SPC PC with OpenSUSE)
You can find a complete tutorial for installing gyacomo on a spcpcXXX machine 
- [Installation tutorial for SPC medusa PC](Installation-tutorial-for-SPC-medusa-PC)

### GNU compiler (tested on a Debian and WSL2 Windows 10)
You can find a complete tutorial for installing gyacomo on a blank Linux distribution 
- [Installation using GNU](Installation-using-GNU)
- [For Perlmutter CPU](Installation-on-Perlmutter)

### For MacOS (tested on a M2 Ventura 13.3)
You can use [HomeBrew](https://brew.sh/) to install the GNU compilers, `open-mpi` and `wget`. For the other libraries, you can simply follow the tutorial as for a GNU installation 
- [Installation using GNU](Installation-using-GNU)
 
For MacOS GNU compiler, yo have to remove the `-wl,--start-group` and `-wl,--end-group` commands in `gyacomo/local/make.inc`. 

## Run tutorial
Once installed, you can run the code following this tutorial
- [Running Gyacomo tutorial](Running-Gyacomo-tutorial)
