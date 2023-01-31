Here is the list of the different input parameters that can be given to GYACOMO. Most of them have default values.

We class them by module. For each species dependent parameter, we write them with the 'a' termination where a=e,i to shorten the lists.

#### Basic

The `BASIC` namelist sets conditions to stop the simulation. It is read in the `basic` module (`basic_mod.F90`).

* `nrun` (integer)- the maximal number of time integration steps. `GYACOMO` stops once nrun is reached
* `dt` (float)- the size of the time steps
* `tmax` (float)- the maximal time in simulation time units. `GYACOMO` stops once tmax is reached
* `maxruntime` (float)- the maximal wallclock run time in seconds. `GYACOMO` stops once 80% of `maxruntime` is reached in order to be sure to have time to save the last state for possible restart purpose.

#### Grid

the `GRID` namelist sets the resolution in all spatial and velocity dimensions. It is read in the `grid` module (`grid_mod.F90`).

* `pmaxa` (integer)- the maximal degree of the Hermite representation for species a. Note that the number of Hermite modes is given by `pmaxa`+1.
* `jmaxa` (integer)- the maximal degree of the Laguerre representation for species a. Note that the number of Laguerre modes is given by `jmaxa`+1.
* `Nx` (integer)- the resolution in x. It is equal to the number of modes in x, i.e. `Nx = Nkx.`
* `Lx` (float)- the box size in x, the radial direction. When magnetic shear is nonzero, this value is overwritten to satisfy the sheared z-boundary conditions. However, it can be forced by setting `Nexc=-1` (see `Nexc` parameter).
* `Ny` (integer)- the resolution in y, the binormal direction. Since we evolve only the positive ky modes, `Nky = Ny/2 + 1`.
* `Ly` (float)- the box size in y.
* `Nz` (integer)- the resolution in z, the parallel direction. Must be at least `Nz=4` for 3D geometries
* `Npol` (integer)- the number of poloidal turns. It can be used to set the length of the z dimension since Lz=2piNpol.
* `Nexc` (integer)- factor to increase `Lx` when the shear is non zero. If set to -1, the `Nexc` factor will be deduced automatically in order to have a box size as close as possible to the given `Lx` parameter.
* `SG` (logical)- staggered grid flag. This flag activate the staggered grid feature that separates the Hermite moments on two grid in z-dimension. The even are defined on a grid that spans from -pi to pi, the odds on a grid from -pi+dz/2 to pi+dz/2. This feature is inspired from the work of Paruta et al. 2018 and is implemented in `GBS` to solve grid separation between fluid density and fluid velocity.\
  It is unclear if the staggered grid is necessary in the gyromoment approach and we usually do not use it. We observed that, in most cases, numerical diffusion in z is sufficient to connect the odd and event Hermite moments.

#### Geometry

The `GEOMETRY` namelist includes all the magnetic equilibrium settings. It is read in the [`geometry` module ](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Modules/geometry)(`geometry_mod.F90`).

* `geom` (string)- the equilibrium magnetic field model. For now, geom can be 'Z-pinch', 's-alpha' or 'miller'. The 'Z-pinch' geometry can be used in 2D (`Nz=1`) or in 3D (`Nz>3)`.
* `q0 (`float)- the safety factor for s-alpha or Miller geometry.
* `shear` (float)- the magnetic shear for s-alpha or Miller geometry.
* `eps` (float)- the inverse aspect ratio for s-alpha or Miller geometry.
* `kappa` (float)- the elongation for Miller geometry.
* `delta` (float)- the triangularity for Miller geometry.
* `zeta` (float)- the squareness for Miller geometry.
* `parallel_bc` (string)- the type of parallel boundary condition that is applied for the modes that are unconnected at the z-boundary because of the shear. 'dirichlet' sets these modes to 0 (as per default in GENE). 'periodic' connects them to modes found by applying periodic boundary condition in the kx grid. 'disconnected' sets all z-BC to 0.

#### OUTPUT_PAR

The `OUTPUT_PAR` namelist contains all the parameters that set the output (fields and frequency). It is read in the `diagnostics_par` module (`diagnostics_par_mod.F90`).

* `nsave_0d` (integer)- period of output in number of steps of the 0D fields. 0D fields are the time traces (heat flux, particle flux)
* `nsave_1d` (integer)- period of output in number of steps of the 1D fields. There is currently no 1D output.
* `nsave_2d` (integer)- period of output in number of steps of the 2D fields. There is currently no 2D output.
* `nsave_3d` (integer)- period of output in number of steps of the 3D fields. 3D fields are phi, psi, densities, temperatures.
* `nsave_5d` (integer)- period of output in number of steps of the 5D fields. 5D fields are the moments. _By extension, this parameter sets the frequency of checkpoint save since a restart uses the last moments snapshot._
* `write_doubleprecision` (logical)- set the floating point precision of the output. It has been observed that double precision output is faster than single precision on Marconi (somehow futils related...).
* `write_gamma` (logical)- to compute and output the particle flux.
* `write_hf` (logical)- to compute and output the heat flux.
* `write_phi` (logical)- to output the electrostatic potential.
* `write_Na00` (logical)- to output the first gyromoment, i.e. the gyrodensity.
* `write_Napj` (logical)- to output all gyromoments.
* `write_Sapj` (logical)- to output the nonlinear terms for all gyromoment equations.
* `write_dens` (logical)- to compute and output the particle density.
* `write_temp` (logical)- to compute and output the particle temperature.
* `job2load` (integer)- the ID of the previous results to load. If `job2load=-1`, the simulation will start from the planned initialization. Otherwise, the program will look for an output called `outputs_XX.h5` with `XX` the double digit version of the parameter job2load (e.g. j`ob2load=1`, `XX=01`) and load the last moments snapshot as an initial condition.

#### MODEL_PAR

The `MODEL_PAR` namelist assembles the parameters related to the physical model in use. It is read in the `model` module (`model_mod.F90)`.

* `CLOS` (integer)- sets the closure model to apply. \
  `CLOS=0` corresponds to zero truncation for all moments with either p or j larger than `pmax` or `jmax`, respectively. \
  `CLOS=1` applies a slightly different closure that truncates moments with a velocity degree (d=p+2j) that is higher than the maximal degree where all moments are presents, e.g. for a set (P,J)=(2,1), the maximal degree is D=2 because not all D=3 moments are present in the (2,1) set, e.g. (3,0). This closure is born from a symmetry argument but does not seem to improve results.
* `NL_CLOS` (integer)- sets the upper bound Nmax on the sum over n in the nonlinear term of the moment hierarchy. \
  `NL_CLOS>=0` sets Nmax = min(NL_CLOS,J-j) for the term Sapj.\
  `NL_CLOS=-1` sets Nmax = J-j all the time.\
  It is recommended to start all nonlinear simulations with `NL_CLOS = 0` and increase it once a steady state is reached. Higher `NL_CLOS` imply higher frequency dynamics which can be hard to resolve and can create numerical instabilities.
* `LINEARITY` (string)- set if the model is linear or nonlinear. 'linear' to solve the linear initial value problem. 'nonlinear' to run a nonlinear simulation.
* `KIN_E` (logical)- set the electron model. 'true' for kinetic electrons. 'false' for adiabatic electrons.
* `mu_x` (float)- numerical diffusion coefficient in the x dimension. This coefficient is normalized by (1/kxmax)^N_HD (see `diff_kx_coeff` variable in the `GRID` module).
* `mu_y` (float)- numerical diffusion coefficient in the y dimension. This coefficient is normalized by (1/kymax)^N_HD (see `diff_ky_coeff` variable in the `GRID` module).
* `N_HD` (integer)- order of the xy numerical diffusion. We recommend using (`N_HD = 4`).
* `mu_z` (float)- numerical diffusion coefficient in the z dimension. This coefficient is normalized by (dz/2)^4. The order of the z numerical diffusion is 4.
* `mu_p` (float)- numerical diffusion coefficient in the Hermite modes. This diffusion is a simple -p^4 Napj with a normalization (1/pmax)^4. We do not use it generally since collision already helps. Another method is do derive d^4/dv^4 f in Hermite moments which gives a more sophisticated version for the Hermite diffusion. It is implemented in `moment_eq_rhs.F90` but commented since not used.
* `mu_j` (float)- numerical diffusion coefficient in the Laguerre modes. This diffusion is a simple -j^4 Napj with a normalization (1/jmax)^4. We do not use it generally since collision already helps dissipating the energy in velocity space.
* `nu` (float)- collision frequency parameter. The normalization is different from GS2 and GENE. Here nu=1 is nu=0.49 in the cited GK codes.
* `tau_a` (float)- normalized temperature tau_a= T_a/T_ref.
* `sigma_a` (float)- normalized mass ratio sigma_a = m_a/m_ref.
* `q_a` (float)- charge number.
* `K_Na` (float)- background density gradient level K_Na = L_ref/L_Na. (omn in GENE)
* `K_Ta` (float)- background temperature gradient level K_Ta = L_ref/L_Ta. (omt in GENE)
* `GradB` (float)- magnetic field gradient strength GradB = L_ref/L_gradB.
* `CurvB` (float)- magnetic field curvature CurvB = L_ref/L_curvB.
* `lambdaD` (float)- Debye length. (not tested)

#### COLLISION_PAR

COLLISION_PAR contains the parameters related to the collision model. It is read in the `collision` module (`collision_mod.F90`).

* `collision_model` (string)- sets the linear collision model that will be used.\
  'LB' sets the Lenhard-Bernstein model. (computed on the fly, only second order velocity diffusion)\
  'DG' sets the Dougherty model. (computed on the fly, second order diffusion + conservation of mass, momentum, and energy. GK corrections available)\
  'SG' sets the Sugama model. (a precomputed matrix is required.)

  'LR' sets the Lorentz/pitch-angle model. (needs a precomputed matrix)\
  'LD' sets the Landau/full-Coulomb model. (needs a precomputed matrix)\
  'none' runs a collisionless simulation.
* `gyrokin_CO` (logical)- turns on or off gyrokinetic effects in the collision model.
* `interspecies` (logical)- turns on or off interpecies collisions (effective on Sugama and Coulomb operators only).
* `mat_file` (string)- path that leads to the precomputed matrix required for all advanced collision operators. This matrix must be computed by the program `COSOlver` (Frei et al.).
* `collision_kcut` (float)- Low pass filter to avoid using high frequency GK collision matrices that are not converged. Mostly useful for GK Coulomb matrices since their convergence is costly for large k. For a k>`collision_kcut`, the matrix at k=kcut is used. Note: setting `collision_kcut=0` is the DK limit of the GK operators and is equivalent to set `gyrokin_CO=false`.

#### INITIAL_CON

`INTIAL_CON` regroups the settings related to the initialization. It is read in the `inital_par` module (`inital_par_mod.F90`).

* INIT_OPT (string)- option of the initialization.\
  'phi' initializes a noise in the electrostatic field and then evolve the moments according to this initial value. This method is probably the surest since it involves a fluctuation in the particle moments and not in the gyromoments.\
  'mom00' initializes the gyrocenter densities (Na00 only).\
  'allmom' intializes a noise in all gyromoments (not recommended).\
  'ppj' initializes a power law in the electrostatic potential (inspired from GENE). May be faster to reach nonlinear saturation.
* `ACT_ON_MODE` (string)- option to activate numerical experiments that we will not detail here since they are meant for beta testing.
* `init_background` (float)- background value for the noise initialization.
* `init_noiselvl` (float)- fluctuation of the noise.
* `iseed` (float)- seed for reproductibility of the initial noise.

#### TIME_INTEGRATION_PAR

`TIME_INTEGRATION_PAR` contains the parameters related to the numerical scheme used for time integration. It is read in the [`time_integration` module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Modules/time_integration) (`time_integration_mod.F90`).

* `numerical_scheme` (string)- Sets the numerical scheme for time integration. Currently the following scheme are implemented:\
  'RK2' for classical Runge-Kutta order 2.\
  'SSPx_RK2' for strong stability preserving Runge-Kutta order 2 (see [Gkeyll](https://gkeyll.readthedocs.io/en/latest/dev/ssp-rk.html)).\
  'RK3' for classical Runge-Kutta order 3.\
  'SSPx_RK3'for strong stability preserving Runge-Kutta order 3 (see [Gkeyll](https://gkeyll.readthedocs.io/en/latest/dev/ssp-rk.html)).\
  'RK4' for classical Runge-Kutta order 4. (Usually the best compromise between stability and accuracy)\
  'DOPRI5' for [Dormand-Prince ](https://en.wikipedia.org/wiki/Dormand%E2%80%93Prince_method)order 5.