This module provides diagnostic parameters for the simulation.
#### Variables

- `write_doubleprecision`: a logical variable that determines whether to write the output in double precision. Default is False.
- `write_gamma`: a logical variable that determines whether to output the particle transport.
- `write_hf`: a logical variable that determines whether to output the heat flux.
- `write_phi`: a logical variable that determines whether to output the potential.
- `write_Na00`: a logical variable that determines whether to output the gyrocenter density.
- `write_Napj`: a logical variable that determines whether to output all moments (equivalent to a checkpoint).
- `write_Sapj`: a logical variable that determines whether to output the nonlinear terms (heavy and useless).
- `write_dens`: a logical variable that determines whether to output the particle density.
- `write_fvel`: a logical variable that determines whether to output the fluid velocity.
- `write_temp`: a logical variable that determines whether to output the temperature.
- `nsave_nd`: an integer variable that determines how often to save nD data. The saves will be done every `nsave_nd` steps with a modulo operation in the [diagnos subroutine](Modules/diagnose).
- `resfile`: a character variable that stores the name of the main result file. It is meant to contain the head + and ending according to the `jobnum`.
- `resfile0`: a character variable that stores the head of the main result file name, per default "outputs".
- `input_fname`: a character variable that stores the input file name.
- `rstfile`: a character variable that stores the restart result file name.
- `job2load`: an integer variable that stores the job number of the checkpoint to load. Setting it to -1 will start a new simulation.
- `fidres, fidmsp, fidfld, fidttr, fidmom, fidggm, fidprf, fidrst`: integer file identifiers for output files.

#### Subroutines

- `diag_par_readinputs`: reads the input parameters.
- `diag_par_outputinputs`: writes the input parameters to the output file.