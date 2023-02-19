The `calculus` module gathers variables and routines used for calculus operations like computing gradients, integrations and interpolations.

#### Variables
- `dz_usu` stores the first derivative finite-difference stencil of order 4.`` It is used in the non-staggered grid simulations to compute parallel gradients.
- `dz_o2e` and `dz_e2o` are stencils for odd-to-even and even-to-odd first derivative, respectively (see Paruta et al. 2018).
- `dz2_usu` is a stencil for second parallel derivative.
- `dz4_usu` is a stencil for fourth parallel derivative used in numerical parallel diffusion.

##### Routines
- `grad_z` computes the parallel first derivative `ddzf` of the input field `f` for a target grid `target` (0 for even, 1 for odd). This routine needs  ghosts cells in the parallel direction which are filled according the desired boundary condition. The derivative is set to 0 if the number of point in z is not large enough (Nz>3).
- `grad_z4` computes the parallel fourth derivative.
- `interp_z` returns `f_out`, the interpolation the field `f_in` on the grid `target` (0 for even, 1 for odd).
- `simpson_rule_z` integrate the field `f` using the Simpson integration rule according to weights `zweights_SR`, defined in the module `grid`.