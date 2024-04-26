We regroup here different experiments done with the Gyacomo code to illustrates features that are implemented in the code.

#### Singular value filtering
You can find [here](Numerical-experiments-and-illustrations/Singular-values-filtering) the study done singular value in Z-pinch turbulence simulations using the [DLRA module](Sources/DLRA). Using LAPACK, we filter at each time step the lowest singular value and study its effect on the turbulence.

#### Parallel spatial diffusion and staggered grid
This [numerical experiment](Numerical-experiments-and-illustrations/Staggered-grid) demonstrates the interest of using a staggered grid in `$z$`, the spatial direction aligned to the magnetic field.