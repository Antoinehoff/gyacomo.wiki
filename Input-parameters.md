Here is the list of the different input parameters that can be given to GYACOMO. Most of them have default values.

We class them by module. For each species dependent parameter, we write them with the 'a' termination where a=e,i to shorten the lists.

#### Basic

The `BASIC` namelist parameters mostly set conditions to stop the simulation.

* `nrun` (integer)- the maximal number of time integration steps. `GYACOMO` stops once nrun is reached
* `dt` (float)- the size of the time steps
* `tmax` (float)- the maximal time in simulation time units. `GYACOMO` stops once tmax is reached
* `maxruntime` (float)- the maximal wallclock run time in seconds. `GYACOMO` stops once 80% of `maxruntime` is reached in order to be sure to have time to save the last state for possible restart purpose.

#### Grid

the `GRID` namelist parameters sets the resolution in all spatial and velocity dimensions.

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

The `GEOMETRY` namelist parameters includes all the magnetic equilibrium settings.

* `geom` (string)- the equilibrium magnetic field model. For now, geom can be 'Z-pinch', 's-alpha' or 'miller'. The 'Z-pinch' geometry can be used in 2D (`Nz=1`) or in 3D (`Nz>3)`.
* `q0 (`float)- the safety factor for s-alpha or Miller geometry.
* `shear` (float)- the magnetic shear for s-alpha or Miller geometry.
* `eps` (float)- the inverse aspect ratio for s-alpha or Miller geometry.
* `kappa` (float)- the elongation for Miller geometry.
* `delta` (float)- the triangularity for Miller geometry.
* `zeta` (float)- the squareness for Miller geometry.
* `parallel_bc` (string)- the type of parallel boundary condition that is applied for the modes that are unconnected at the z-boundary because of the shear. 'dirichlet' sets these modes to 0 (as per default in GENE). 'periodic' connects them to modes found by applying periodic boundary condition in the kx grid. 'disconnected' sets all z-BC to 0.

#### OUTPUT_PAR

#### MODEL_PAR

#### COLLISION_PAR

#### INITIAL_CON

#### TIME_INTEGRATION_PAR