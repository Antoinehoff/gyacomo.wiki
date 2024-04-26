We regroup here different experiments done with the Gyacomo code to illustrates features that are implemented in the code.

#### Singular value filtering
This [experiment](Numerical-experiments-and-illustrations/Singular-values-filtering) studies the singular value spectrum in Z-pinch turbulence simulations using the [DLRA module](Sources/DLRA). We filter with SVD from LAPACK the lowest singular value at each time step  and study its effect on the turbulence.

#### Parallel spatial diffusion and staggered grid
This [numerical experiment](Numerical-experiments-and-illustrations/Staggered-grid) demonstrates the interest of using a staggered grid in `$z$`, the spatial direction aligned to the magnetic field. We compare in basic CBC simulation (use `sh new_prob.sh`) the impact of using no diffusion, numerical diffusion or a staggered grid representation in the `$z$` direction.

#### Gyacomo 22 vs. Gyacomo 23
This [page](Numerical-experiments-and-illustrations/Gyacomo-23-version) shows the improvement of the code after the 2023 rewriting. In particular, it explains what was changed and compare the performances quantitatively

#### Optimization of the z gradient routine
We present [here](Numerical-experiments-and-illustrations/Optimization-of-the-z-gradient-routine) optimizations done on the parallel gradient computation routine. 
