The basic module stores variables meant to be accessed in a large range of routines.

#### Variables
- The MPI parallel environement variables which gather process ID, groups, communicators, ranks, neighbors, and number of processes, for every parallel dimension (p,kz,z).
- The current ID of the simulation in `jobnum` which is used for input and output.
- Logical flags to stop the simulation in case of normal ending or crash (`nlend`, `crashed`).
- Counters for diagnostics (`step`,`cstep`,`iframeNd`)
- Adresses of input and stop file from `STDIN` (`lu_in`,`lu_stop`)
- A set of timers to measure computation time in multiple sections of the code (`t0` is the start time, `t1` the end time and `tc` the cumulative)
- `GATHERV_OUTPUT` is a flag that decides if the FUTILS routines used in the `diagnose` module are the parallel ones or sequential ones. (Parallel is very slow and not trustworthy)

#### Routines
- A set of routines to allocate arrays (`allocate_arrays`) based on an interface to handle every type (double precision, double complex, integer, 
 and logical).
- `basic_data` reads the namelist `BASIC` in the input file
- `basic_outputinputs` writes the module variables in the output hdf5 file
- `find_input_file` looks for the input file of the form `fort_XX.90` with XX, between 00 and 99, is the ID of the simulation that is specified by the user when running the code (first or fourth argument). It is then stored in  `jobnum`. If nothing is provided, it looks for an input file called `fort.90`.
- `daytim` prints simply the current date and time in the terminal.
- `display_h_min_s` displays the time in second given as an input in the dd hh mm ss format (used for displaying the total simulation time in a UX friendly way at the end of the simulation).