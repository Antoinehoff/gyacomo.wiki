The module `array` contains the declaration of auxiliary arrays used in the program. Some of these arrays are meant to be updated at each time integration substeps (non adiab moments, nonlinear terms, RHS etc.). Some are just computed once in the begining of the run (kernels, dnjs etc.) They are not considered as the main variables but auxiliary ones. This is why there are not in the [fields module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Sources/fields). The only exception is the `phi` variable which is delared in the `fields` module because of the mathematical formulation of the model. In details, the `array` module contains:

- the RHS of the moment hierarchy equations `moments_rhs-` (see [moments_eq_rhs routine](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Sources/moments_eq_rhs))
- the non adiabatic moments `nadiab_moments` (see [processing module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Sources/processing))
- the z-derivatives `ddz-` and interpolants `interp` (see [processing module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Sources/processing))
- some fields zonal (ky=0) `ZF-` and non-zonal (kx=0) components `NZ-`
- the nonlinear terms `Sapj` (see [nonlinear module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Sources/nonlinear))
- the collision matrix coefficients `Cabpj` (see [collision module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Sources/collision))
- the collision terms `TColl-` (see [collision module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Sources/collision))
- the nonlinear coefficients for the Laguerre product identity `dnjs` (see [coeff module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Sources/coeff))
- the linear coefficients related to the Hermite-Laguerre identities `xn-` `yn-` `zn-`. Their nomenclature is the following: the first letter is meant to separate them between the different linear terms (`xn-` for perp grad B, `yn-` and `zn-` for parallel terms, and `xphi-` and `xpsi-` for EM drive). The ending is based on the degree of multiplied moments `pp1` stands for $`p+1`$, `pm1` for $`p-1`$ etc.
- The kernel coming from the Laguerre-Bessel decomposition `kernel-` (see [numerics module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Sources/numerics))
- The inverse of Poisson and Ampere operators to avoid recomputation `inv-op` (see [numerics module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Sources/numerics))
- Compressed Hermite-Laguerre spectrum `N-pj` (see [processing module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Sources/processing))
- fluid moments, density `dens-`, bulk parallel and perpendicular velocity `u-` and temperatures `T-`. (see [processing module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Sources/processing))

The [memory module](Sources/memory) allocate the memory of these arrays. One can find there a table gathering the dimensions of each arrays of the code.