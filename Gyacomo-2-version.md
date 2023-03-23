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

## Performance Test

### 1st test: 2D Z-pinch (5x3x128x48), dt = 0.01, Tmax = 50, Nproc_p = 1, Nproc_ky = 6, Nproc_z = 1, beta=0 (only even p), DGGK

* Process is faster (14s against 21s)
* Checkfield is slower by far (takes 20% of cpu time vs 5% before)
  * It is not obvious where the discrepency resides. Maybe it is due to the increase of dimensionality of the moments array (7D to 8D)
  * It is overpass by redisigning the checkfield subroutine. It now test nan and inf on the field phi that is much smaller. Moreover, we apply anti-aliasing for the current updatetlevel only. Same for symmetry.
  * After this optimization, checkfiled cost 2.4% of cpu time.
* Advance_moments is faster due to the fact that we do not use the advance_fields routine anymore but we wrote explicitely the loops over all array elements. (2x speedup)
* The nonlinear term evaluation time is very similar in both versions
* The evaluation of the Dougherty collision operator is slightly slower for not obvious reasons.
* The Poisson solver is faster but its cost is insignificant anyway.
* The collision with COSOLVER matrices is comparable to before but it was done by combining the Caa matrices with CabT to apply it only once on the nadiab_moment array in apply_COSOlver_mat routine. There is still a small speed down of the evaluation of the cosolver collision term.
* moment_rhs routine is also slightly slower. I tested to swap loops to avoid loading too much p_int variables but it did not change the comp. time. Removing the IF that check for closure does not affect either.
* Closure is also slower (2s against 0.7s).

### 2nd test: 2D Z-pinch (5x3x128x48), dt = 0.01, Tmax = 10, Nproc_p = 2, Nproc_ky = 3, Nproc_z = 1, beta=0.01 (all p), SGGK

_Gyacomo 2 (left) vs Gyacomo 1 (right)_

![Screenshot_20230322_120036](uploads/3efa4733e3107e792598f7b1c6e53ad2/Screenshot_20230322_120036.png)

* I tried a new version to exchange the p ghosts by creating a 1D slice and exchanging it for each other indices. This version is much more costly than previously (20% cpu time instead of 1.3%).

### 3rd test: CBC s-alpha (5x3x128x48x16), dt = 0.01, Tmax = 25, Nproc_p = 1, Nproc_ky = 6, Nproc_z =1, adiab e, DGDK

* The new version is faster by far when considering the cyclone base case (10min 46s against 22min 56s !)

### 4th test: CBC s-alpha (5x3x128x48x16), dt = 0.01, Tmax = 25, Nproc_p = 1, Nproc_ky = 3, Nproc_z = 2, adiab e

* This parallelization (1,3,2) leads to slightly faster results than the one of (1,6,1) used in the 3rd test. (21min 37s against 22min 56s)