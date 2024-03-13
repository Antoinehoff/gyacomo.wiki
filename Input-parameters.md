Here is the list of the different input parameters that can be given to GYACOMO. Most of them have default values.

#### Basic

The `BASIC` namelist sets conditions to stop the simulation. It is read in the [basic module](Sources/basic).

* `nrun` (integer)- the maximal number of time integration steps. `GYACOMO` stops once nrun is reached
* `dt` (float)- the size of the time steps
* `tmax` (float)- the maximal time in simulation time units. `GYACOMO` stops once tmax is reached
* `maxruntime` (float)- the maximal wallclock run time in seconds. `GYACOMO` stops once 80% of `maxruntime` is reached to be sure to have time to save the last state for possible restart purposes.

#### Grid

the `GRID` namelist sets the resolution in all spatial and velocity dimensions. It is read in the [grid module](Sources/grid).

* `pmax` (integer)- the maximal degree of the Hermite basis. Note that the number of Hermite modes is given by `pmax`+1.
* `jmax` (integer)- the maximal degree of the Laguerre basis. Note that the number of Laguerre modes is given by `jmax`+1.
* `Nx` (integer)- the resolution in x. It is equal to the number of modes in x, i.e. `Nx = Nkx.`
* `Lx` (float)- the box size in x, the radial direction. When magnetic shear is nonzero, this value is overwritten to satisfy the sheared z-boundary conditions. However, it can be forced by setting `Nexc=-1` (see `Nexc` parameter).
* `Ny` (integer)- the resolution in y, the binormal direction. Since we evolve only the positive ky modes, `Nky = Ny/2 + 1`.
* `Ly` (float)- the box size in y.
* `Nz` (integer)- the resolution in z, the parallel direction. Must be at least `Nz=4` for 3D geometries
* `Npol` (integer)- the number of poloidal turns. It can be used to set the length of the z dimension since Lz=2piNpol.
* `Nexc` (integer)- factor to increase `Lx` when the shear is non-zero. If set to -1, the `Nexc` factor will be deduced automatically to have a box size as close as possible to the given `Lx` parameter.
* `SG` (logical)- staggered grid flag. This flag activates the staggered grid feature that separates the Hermite moments on two grids in the z-dimension. The even are defined on a grid that spans from -pi to pi, and the odds on a grid from -pi+dz/2 to pi+dz/2. This feature is inspired by the work of Paruta et al. 2018 and is implemented in `GBS` to solve grid separation between fluid density and fluid velocity.\
  It is unclear if the staggered grid is necessary in the gyromoment approach and we usually do not use it. We observed that, in most cases, numerical diffusion in z is sufficient to connect the odd and event Hermite moments.

#### Geometry

The `GEOMETRY` namelist includes all the magnetic equilibrium settings. It is read in the [geometry module](Sources/geometry).

* `geom` (string)- the equilibrium magnetic field model. For now, geom can be 'Z-pinch', 's-alpha', or 'miller'. The 'Z-pinch' geometry can be used in 2D (`Nz=1`) or in 3D (`Nz>3)`.
* `q0 (`float)- the safety factor for s-alpha or Miller geometry.
* `shear` (float)- the magnetic shear for s-alpha or Miller geometry.
* `eps` (float)- the inverse aspect ratio for s-alpha or Miller geometry.
* `kappa` (float)- the elongation for Miller geometry.
* `s_kappa` (float)- elongation shear for Miller geometry.
* `delta` (float)- the triangularity for Miller geometry.
* `s_delta` (float)- the triangularity shear for Miller geometry.
* `zeta` (float)- the squareness for Miller geometry.
* `s_zeta` (float)- the squareness shear for Miller geometry.
* `parallel_bc` (string)- the type of parallel boundary condition that is applied for the modes that are unconnected at the z-boundary because of the shear. 'dirichlet' sets these modes to 0 (as per default in GENE). 'periodic' connects them to modes found by applying periodic boundary condition in the kx grid. 'disconnected' sets all z-BC to 0.
* `Npol`(real)- number of poloidal turns. Real variable to change the length continuously in 3D Z-pinch geometry.

#### Diagnostics

The `DIAGNOSTICS` namelist contains all the parameters that set the output (fields and frequency). It is read in the [diagnostic module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Sources/diagnostics).

* `nsave_0d` (integer)- period of output in number of steps of the 0D fields. 0D fields are the time traces (heat flux, particle flux)
* `nsave_1d` (integer)- period of output in number of steps of the 1D fields. There is currently no 1D output.
* `nsave_2d` (integer)- period of output in number of steps of the 2D fields. There is currently no 2D output.
* `nsave_3d` (integer)- period of output in number of steps of the 3D fields. 3D fields are phi, psi, densities, and temperatures.
* `nsave_5d` (integer)- period of output in number of steps of the 5D fields. 5D fields are the moments. _By extension, this parameter sets the frequency of checkpoint save since a restart uses the last gyromoment snapshot._
* `write_doubleprecision` (logical)- set the floating point precision of the output. It has been observed that double precision output is faster than single precision on Marconi (somehow futils related...).
* `write_gamma` (logical)- to compute and output the particle flux.
* `write_hf` (logical)- to compute and output the heat flux.
* `write_phi` (logical)- to output the electrostatic potential.
* `write_Na00` (logical)- to output the first gyromoment, i.e. the gyrodensity.
* `write_Napj` (logical)- to output all gyromoments.
* `write_Sapj` (logical)- to output the nonlinear terms for all gyromoment equations.
* `write_dens` (logical)- to compute and output the particle density.
* `write_temp` (logical)- to compute and output the particle temperature.
* `job2load` (integer)- the ID of the previous results to load. If `job2load=-1`, the simulation will start from the planned initialization. Otherwise, the program will look for an output called `outputs_XX.h5` with `XX` the double-digit version of the parameter job2load (e.g. j`ob2load=1`, `XX=01`) and load the last gyromoment snapshot as an initial condition.

#### Model

The `MODEL` namelist assembles the parameters related to the physical model in use. It is read in the [model module](Sources/model).

* `LINEARITY` (string)- set if the model is linear or nonlinear. 'linear' to solve the linear initial value problem. 'nonlinear' to run a nonlinear simulation.
* `Na`(integer)- number of species to evolve (must correspond to the number of `SPECIES` namelist)
* `KIN_E` (logical)- set the electron model. 'true' for kinetic electrons. 'false' for adiabatic electrons.
* `mu_x` (float)- numerical diffusion coefficient in the x dimension. This coefficient is normalized by (1/kxmax)^N_HD (see `diff_kx_coeff` variable in the `GRID` module).
* `mu_y` (float)- numerical diffusion coefficient in the y dimension. This coefficient is normalized by (1/kymax)^N_HD (see `diff_ky_coeff` variable in the `GRID` module).
* `N_HD` (integer)- order of the xy numerical diffusion. We recommend using (`N_HD = 4`).
* `mu_z` (float)- numerical diffusion coefficient in the z dimension. This coefficient is normalized by (dz/2)^4. The order of the z numerical diffusion is 4.
* `mu_p` (float)- numerical diffusion coefficient in the Hermite modes. This diffusion is a simple -p^4 Napj with a normalization (1/pmax)^4. We do not use it generally since collision already helps. Another method is do derive d^4/dv^4 f in Hermite moments which gives a more sophisticated version of the Hermite diffusion. It is implemented in `moment_eq_rhs.F90` but commented (not used).
* `mu_j` (float)- numerical diffusion coefficient in the Laguerre modes. This diffusion is a simple -j^4 Napj with a normalization (1/jmax)^4. We do not use it generally since collision already helps dissipate the energy in velocity space.
* `nu` (float)- collision frequency parameter. The normalization is different from GS2 and GENE. Here nu=1 is nu=0.49 in the cited GK codes.
* `GradB` (float)- magnetic field gradient strength GradB = L_ref/L_gradB.
* `CurvB` (float)- magnetic field curvature CurvB = L_ref/L_curvB.
* `lambdaD` (float)- Debye length. (not tested)

#### Closure

The closure namelist is used to set the method closing the gyromoment hierarchy and the related parameters. It is read in the [closure module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Sources/closure).

* `hierarchy_closure` (string)- sets the closure model to apply. \
  `truncation` corresponds to zero truncation for all moments with either p or j larger than `pmax` or `jmax`, respectively. \
  `max_degree` sets to zero all moments of degree larger than `dmax`.
* `dmax`(integer)- Used in the `max_degree` truncation. If `dmax`=-1, the max degree is set automatically to the maximal degree where all moments of this degree can be evolved, e.g. for a set (P,J)=(2,1), the maximal degree is D=2 because not all D=\>3 moments are present in the (2,1) set, e.g. (2,1) is here but (3,0) is not. This closure is born from a symmetry argument but its impact is still an open question.
* `nonlinear_closure` (string)- sets the upper bound Nmax on the sum over n in the nonlinear term of the moment hierarchy. \
  `truncation` truncates the FLR sum to `nmax` for the term Sapj.\
  `anti_laguerre_aliasing` sets Nmax = J-j all the time.\
  It is recommended to start all nonlinear simulations using `NL_CLOS = 0` and increase it once a steady state is reached. Higher `NL_CLOS` implies higher frequency dynamics which can be hard to resolve and can create numerical instabilities.
* `nmax`(integer)- truncate the nonlinear sum manually if `nonlinear_closure` is set to `truncation`. If `nmax` is set to -1, the sum is maximized, i.e. `nmax` = min(nmax,J-j)

#### Species

The `SPECIES` namelist contains the parameters of a species to evolve in the simulation. One can add multiple instances of `SPECIES`. It is read in the [species module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Sources/species). The code reads the `Na` first namelists in the input file.

* `name_` (string)- name of the species
* `tau_` (float)- normalized temperature tau\_= T_a/T_e.
* `sigma_` (float)- normalized mass ratio sigma\_ = m_a/m_i.
* `q_` (float)- charge number.
* `K_N_` (float)- background density gradient level K_N\_ = L_ref/L_N. (omn in GENE)
* `K_T_` (float)- background temperature gradient level K_T\_ = L_ref/L_T. (omt in GENE)

#### Collision

`COLLISION` contains the parameters related to the collision model. It is read in the [collision module](Sources/collision).

* `collision_model` (string)- sets the linear collision model that will be used.\
  'LB' sets the Lenhard-Bernstein model. (computed on the fly, only second-order velocity diffusion)\
  'DG' sets the Dougherty model. (computed on the fly, second order diffusion + conservation of mass, momentum, and energy. GK corrections available)\
  'SG' sets the Sugama model. (a pre-computed matrix is required.)

  'LR' sets the Lorentz/pitch-angle model. (needs a precomputed matrix)\
  'LD' sets the Landau/full-Coulomb model. (needs a precomputed matrix)\
  'none' runs a collisionless simulation.
* `GK_CO` (logical)- turns on or off gyrokinetic effects in the collision model.
* `interspecies` (logical)- turns on or off interspecies collisions (effective on Sugama and Coulomb operators only).
* `mat_file` (string)- the path that leads to the precomputed matrix required for all advanced collision operators. This matrix must be computed by the program `COSOlver` (Frei et al.).
* `collision_kcut` (float)- Low pass filter to avoid using high-frequency GK collision matrices that are not converged. Mostly useful for GK Coulomb matrices since their convergence is costly for large k. For a k\>`collision_kcut`, the matrix at k=kcut is used. Note: setting `collision_kcut=0` is the DK limit of the GK operators and is equivalent to set `gyrokin_CO=false`.

#### Initial

`INITIAL` regroups the settings related to the initialization. It is read in the [inital module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Sources/initial).

* INIT_OPT (string)- main option of the initialization.\
  'phi' initializes a noise in the electrostatic field and then evolves the moments according to this initial value. This method is probably the surest since it involves a fluctuation in the particle moments and not in the gyromoments.\
  'mom00' initializes the gyrocenter densities (Na00 only).\
  'allmom' initializes a noise in all gyromoments (not recommended).\
  'ppj' initializes a power law in the electrostatic potential (inspired by GENE). Can be faster to reach nonlinear saturation.
* `init_background` (float)- background value for the noise initialization.
* `init_noiselvl` (float)- fluctuation of the noise.
* `iseed` (float)- seed for reproducibility of the initial noise.

#### Time integration

`TIME_INTEGRATION` contains the parameters related to the numerical scheme used for time integration. It is read in the [time_integration module](/Sources/time_integration).

* `numerical_scheme` (string)- Sets the numerical scheme for time integration. Currently, the following schemes are implemented:\
  'RK2' for classical Runge-Kutta order 2.\
  'SSPx_RK2' for strong stability preserving Runge-Kutta order 2 (see [Gkeyll](https://gkeyll.readthedocs.io/en/latest/dev/ssp-rk.html)).\
  'RK3' for classical Runge-Kutta order 3.\
  'SSPx_RK3'for strong stability preserving Runge-Kutta order 3 (see [Gkeyll](https://gkeyll.readthedocs.io/en/latest/dev/ssp-rk.html)).\
  'RK4' for classical Runge-Kutta order 4. (Usually the best compromise between stability and accuracy)\
  'DOPRI5' for [Dormand-Prince ](https://en.wikipedia.org/wiki/Dormand%E2%80%93Prince_method)order 5.