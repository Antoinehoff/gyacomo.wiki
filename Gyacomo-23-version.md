## Summary of Changes and Optimization in Gyacomo Code Version 2.0

### Physics Representation Changes

* Extended code to handle an arbitrary number of species
  * Merged arrays `moments_i` and `moments_e` into one array called `moments` with one dimension per species
  * New `moments` array is now 7D (species, p, j, ky, kx, z, timelevel)
* Introduced new source file called `species`
  * Contains arrays like `tau_a`, `sigma_a`, `q_a` that store normalized temperatures, masses, and charges
  * Includes 2D array `nu_ab` that represents collisional tensor `nu(a, b)`
  * Module `species` reads inputs like in GENE, looking for each possible species namelist. For each namelist, a new species will be added.
  * Number of species is set by `Na` parameter in `model` module
* `model` module has `Na` parameter for number of species. Also includes a flag to activate adiabatic electron response and parameters to set the electron temperature etc without setting an electron species "class"
* No more redundant species-dependent routines like `heat_flux_i`, `heat_flux_e`, etc.
* Polynomial basis size is now the same for each species.
* Introduced new source file called `cosolver_interface` containing routines to load, build, and apply cosolver matrices

### Numerical Changes

* All processes now have arrays with indices from 1 to `local_ndim` with dimensions `a`, `p`, `j`, `kx`, `ky`, `z`. Start and end indices (e.g., `ikxs`, `ikxe`) are kept but not used to do loops anymore.
* Ghosted dimensions (`p`, `j`, `z`) start at 1 where 1 is the most "left" ghost cell (e.g., for `p` that has two ghosts at each domain end, 1 corresponds to the first `p` index minus 2).
* To access the "interior" points of these dimensions, one must shift the indices by `Ng/2` where `Ng` is the number of ghosts. In many places in the code, loops are done between 1 and `local_n` and interior indices (e.g., `izi`) are defined to loop over the interior points of the ghosted dimensions.
* With the new indexation, the subroutines that take array as arguments do not create copies anymore. When needed, a copy is created manually so that it is explicit and visible (e.g., the computation of `z`-gradients in `processing` module).
* All dimensions now have a `local_n_offset` variable that accounts for the offset of the start index with respect to the real indexation. The equivalency between old and new indexation writes, e.g., for the `z` dimension, `izs = 1+local_nz_offset+ngz/2` and `ize = local_nz + local_nz_offset + ngz/2`
* The code can now run in single or double precision. The variable `dp` has been replaced by `xp`, representing a generic precision. `xp` is then set according to compilation options, either to `REAL32` or `REAL64` value in the `prec_const` module. The precision used in MPI is also changed in accordance. To compile in single precision, one has to define the `SINGLE_PRECISION` when the compiler is called, e.g. `mpiifort -DSINGLE_PRECISION ...`.

## Performance Test

I present here a performance test using the cyclone base case parameters. This test is done on my local desktop machine with a 6 cores intel i7 coffee lake CPU.

### CBC s-alpha (5x3x128x48x16), dt = 0.01

* The new version is faster by far when considering the cyclone base case (we can do twice as much steps in the same time see figure under)

  ![prof_cbc_gyac23vs22](uploads/bcc71596858a427c85f6974c446ef8e8/prof_cbc_gyac23vs22.png)
* The major gain resides in the advance_field method that is now an explicit loop instead of a loop over p,j and a call to a function looping over kx,ky,z.
* The checkfield routine is also much faster because it checks the sum of phi and not the sum of all moments.
* The parallelization is not optimal with more than one proc. in the Hermite distribution (see figure under). The ghosts communication explodes because of the exchanges of p ghosts. It is expected to be efficient only when Np_local>>Ngp=4. Here Np_local = 2

  ![prof_cbc_gyac2](uploads/00d9b30bcbff6a1ba0250d415f9fb1e9/prof_cbc_gyac2.png)