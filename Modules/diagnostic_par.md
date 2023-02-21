This module provides diagnostic parameters for the simulation.
#### Variables

- `write_doubleprecision`: a logical variable that determines whether to write the output in double precision. Default is False.
- `write_gamma`: a logical variable that determines whether to output the particle transport.
- `write_hf`: a logical variable that determines whether to output the heat flux.
- `write_phi`: a logical variable that determines whether to output the potential.
- `write_Na00`: a logical variable that determines whether to output the density of the background ions.
- `write_Napj`: a logical variable that determines whether to output the density of the ions in each bin.
- `write_Sapj`: a logical variable that determines whether to output the entropy of the ions in each bin.
- `write_dens`: a logical variable that determines whether to output the density of the particles.
- `write_fvel`: a logical variable that determines whether to output the fluid velocity.
- `write_temp`: a logical variable that determines whether to output the temperature.
- `nsave_0d`: an integer variable that determines how often to save 0D data.
- `nsave_1d`: an integer variable that determines how often to save 1D data.
- `nsave_2d`: an integer variable that determines how often to save 2D data.
- `nsave_3d`: an integer variable that determines how often to save 3D data.
- `nsave_5d`: an integer variable that determines how often to save 5D data.
- `resfile`: a character variable that stores the name of the main result file.
- `resfile0`: a character variable that stores the head of the main result file name.
- `input_fname`: a character variable that stores the input file name.
- `rstfile`: a character variable that stores the restart result file name.
- `job2load`: an integer variable that stores the job number of the checkpoint to load.
- `fidres, fidmsp, fidfld, fidttr, fidmom, fidggm, fidprf, fidrst`: integer file identifiers for output files.

#### Subroutines

- `diag_par_readinputs`: reads the input parameters.
- `diag_par_outputinputs`: writes the input parameters to the output file.