The module `array` contains the declaration of auxiliary arrays used in the program. Some of these arrays are meant to be updated at each time integration substeps (non adiab moments, nonlinear terms, RHS etc.). Some are just computed once in the begining of the run (kernels, dnjs etc.) They are not considered as fields for this reason. The only exception is the phi variable which is delared in the `fields` module because of the mathematical formulation of the model. In this category of array we put

- the RHS of the moment hierarchy equations `moments_rhs\_`\*
- the non adiabatic `moments nadiab_moments\_`\*
- the z-derivatives `ddz\_`\* and interpolants `interp\_`\*
- some fields zonal (ky=0) \*`\_ZF` and non-zonal (kx=0) components \*`\_NZ`
- the nonlinear terms `S`\*`pj`
- the collision matrix coefficients `C`\*\*`pj\_`\*
- the collision terms `TColl\_`\*
- the nonlinear coefficients for the Laguerre product identity `dnjs`
- the linear coefficients related to the Hermite-Laguerre identities `xn`\* `yn`\* `zn`\*. Their nomenclature is the following: the first letter is meant to separate them between the different linear terms (`xn` for perp grad B, yn and `zN` for parallel terms, and `xphi` drive). The ending is based on the degree of multiplied moments `pp1` stands for p+1, `pm1` for p-1 etc.
- The kernel coming from the Laguerre-Bessel decomposition `kernel\_`\*
- inverse of Poisson and Ampere operators to avoid recomputation `inv\_`\*`\_op`
- compressed Hermite-Laguerre spectrum `N`\*`pj`
- fluid moments, density `dens\_`\*, bulk parallel and perpendicular velocity `u`\* and temperatures `T`\*.