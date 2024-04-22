Here, we list the changes that should be done in order to improve GYACOMO

### Physical fidelity improvements

* [ ] Add and benchmark pressure effects (e.g. alpha not 0 in s-alpha)
* [ ] Add rhostar effects
* [ ] Take into account staggered grid in the computation of the transport when electro magnetic effects are included (see e.g. `processing_mod.F90` compute_radial_transport)
* [ ] Add parallel momentum flux computation
* [x] Add electromagnetic contribution to the fluxes
* [ ] Add Dougherty multi-species
* [ ] Add nonlinear correction factor in ExB bckg shear (started but does not work)
* [ ] Add parallel magnetic field fluctuations

### Performance improvements

* [ ] Allow for the evolution of only one ky mode in linear simulations
* [ ] Test different ways of antialiasing (e.g. GENE and phase shift) to solve the number of Fourier modes provided (and not 2/3)
* [ ] Improve the computation of the collision with cosolver matrix (very costly at high number of moments)
* [x] Single precision mode
* [x] Track any temporary array creation and resolve them (e.g.`In call to DOUGHERTYGK_AA, an array temporary was created for argument #14`)

### Programming design improvements

* [ ] Move time related variables from the `basic` module to the `time_integration` module.
* [x] Replace ion/electron specific routines by generic ones in the Sources `processing`, `collision`, `ghosts`
* [ ] General use of LAPACK, especially for collision matrix but also for linear par of the RHS. (this may require to combine p and j dimensions)
* [x] Add units module to display physical quantities