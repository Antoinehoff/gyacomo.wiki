The `diagnostics` module gathers all outputs from the code to the output file.
The output file is in HDF5 format and the routine uses the [FUTILS library] (https://c4science.ch/diffusion/FUTILS/) (see [INSTALLATION.txt](INSTALLATION.txt) to install it) and creates, opens and writes the output file `outputs_XX.h5` with XX the `jobnum` value from 00 to 99 (see [basic](Sources/basic)).

The diagnostics are arranged according to their dimension (0D for time series, 3D for xyz or pjz outputs and 5D for the whole set of gyromoments).
The variables that control which data to output and at which frequency are located in the [diagnostic_par module].

#### Diagnostic initialization
First, the parameters for the diagnostics (see variable section below) are read through `diag_par_readinputs` and are printed in the output file using `diag_par_outputinputs`.
At the first time step, the output file is created and some operators and metrics are written in it. The initial state is also fully written.

#### Periodic diagnostic
Then, the diagnose routine is called after each time-step and routines located in the [processing module](Sources/processing) are called when a particular diagnostic must be done according to their frequency with a `if` statement of the type `if (MOD(cstep, nsave_nd))` with `n` the dimension of the output.
This is done for numerous diagnostics, e.g. transport, fluid moments or x,y averaged gyromoments `Napjz`.
This routine also streams basic information in the terminal. 
There is a feature related to the `spit_snapshot_check` routine that allows to output the current state of the electrostatic field in a .txt format file. To trigger this diagnostic, the user must create a file named `check_phi` in the directory where the code is running.

#### Finalization
When the simulation ends without a crash (see [tesend](Sources/tesend)), the routine is called a last time to write the final state of all moments allowing for a possible restart from this state (see the [restart module](Sources/restart)).
This is avoided if the simulation crashed so that the restart one can restart with a state of the system before it crashes.

#### Note
Killing the program during a run corrupts the HDF5 output file making it impossible to read. This can be avoided by triggering the control stop procedure by creating a file named `my_stop` in the directory where the program runs (see [tesend](Sources/tesend)).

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
- `nsave_nd`: an integer variable that determines how often to save nD data. The saves will be done every `nsave_nd` steps with a modulo operation in the [diagnos subroutine](Sources/diagnose).
- `resfile`: a character variable that stores the name of the main result file. It is meant to contain the head + and ending according to the `jobnum`.
- `resfile0`: a character variable that stores the head of the main result file name, per default "outputs".
- `input_fname`: a character variable that stores the input file name.
- `rstfile`: a character variable that stores the restart result file name.
- `job2load`: an integer variable that stores the job number of the checkpoint to load. Setting it to -1 will start a new simulation.
- `fidres, fidmsp, fidfld, fidttr, fidmom, fidggm, fidprf, fidrst`: integer file identifiers for output files.