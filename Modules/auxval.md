The auxval subroutine sets auxiliary values at the beginning of a simulation.
In more details, it performs the following actions:

- Determines the distribution of the ky-grid depending on whether the simulation is linear or nonlinear. If it is nonlinear, the subroutine calls the `init_grid_distr_and_plans` routine from the [fourier module](Modules/fourier) that uses FFTW MPI routines to initialize the ky-grid parallelization. If it is linear, the subroutine calls the init_1Dgrid_distr routine to set up a manual, even-distributed y-grid distribution.
- Calls various subroutines to initialize the other grids , including `set_pgrid`, `set_jgrid`, `set_kxgrid`, `set_kygrid`, and `set_zgrid`. These subroutines set up the Hermite (`$v_\parallel$`), Laguerre (`$\mu$`), radial (`$k_x$`), binormal (`$k_y$`), and field-aligned (`$z$`) discrete grids, respectively (see [grid module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Modules/grid)).
- Calls the [memory subroutine](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Modules/memory) to allocate memory for the global arrays used in the simulation.
- Calls the `init_parallel_var` subroutine from the [parallel module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Modules/parallel) to initialize the MPI parallel environment.
- Calls the `eval_magnetic_geometry` subroutine from the [geometry module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Modules/geometry) to precompute the metric, Jacobian and magnetic gradients.
- Calls the `compute_lin_coeff` subroutine from the [numerics module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Modules/numerics) to precompute the coefficients for the linear part of the RHS.
- 
- Calls the `evaluate_kernels`subroutine from the [numerics module] to precompute the kernels.
- 
- Calls the evaluate_EM_op subroutine to compute the inverse of the Poisson and Ampere operators.
- 
- If the simulation is nonlinear, the build_dnjs_table subroutine is called to precompute the Laguerre nonlin product coefficients.
- 
- Displays the parallel settings for each processor in the simulation.
- 
- Prints a message indicating the maximum Nepj and Nipj degree if the closure is set to 1 and the simulation is in the electrokinetic mode.