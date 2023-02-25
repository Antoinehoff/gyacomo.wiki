We download the files from the [FM website](https://dmsmith.lmu.build/) and simply compile them manually (the Makefile may not work).
```
wget https://dmsmith.lmu.build/FM1.4/FM_files.zip
unzip FM_files.zip
mv FM_files FM
cd FM
gfortran fmsave.f95  -c -O3
gfortran fm.f95  -c -O3
gfortran fmzm90.f95  -c -O3
gfortran TestFM.f95  -c -O3
gfortran  fmsave.o  fm.o  fmzm90.o  TestFM.o  -o TestFM
./TestFM
gfortran SampleFM.f95  -c -O3
gfortran  fmsave.o  fm.o  fmzm90.o  SampleFM.o -o SampleFM
./SampleFM
```
we  create the library
```
mkdir lib
ar r libfm.a fm.o fmsave.o fmzm90.o
mv libfm.a lib
```
we gather all .mod in one directory
```
mkdir mod
mv *.mod mod
```