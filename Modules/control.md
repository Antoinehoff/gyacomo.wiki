This subroutine controls the overall flow of the program. The code consists of three main parts: prologue, main loop, and epilogue. The program initializes parallelism, reads input parameters, sets auxiliary values, creates the initial state, performs initial diagnostics, and enters the main loop.

### Prologue
The prologue has five steps:

1. Initialize the parallel environment by calling the ppinit subroutine.
2. Define data specific to the run by calling the basic_data subroutine.
3. Read input parameters from input file by calling the readinputs subroutine.
4. Set auxiliary values (allocate arrays, set grid, ...) by calling the auxval subroutine.
5. Create initial state by calling the inital subroutine.

### Main Loop
The main loop is the core of the program. It consists of a time integration loop that iteratively calls the [stepon subroutine](Modules/stepon) to advance the simulation in time. In each iteration, the [diagnose subroutine](Modules/diagnose) is called to perform diagnostics on the current state of the system. The main loop continues until the program reaches the specified end time or another exit condition is met (see [tesend](Modules/tesend).

### Epilogue
The epilogue has two steps:

1. Perform final diagnostics by calling the diagnose subroutine with an argument of -1 to indicate that the final diagnostics are being performed.
2. End the run by calling the endrun subroutine.
At the end of the program, the [ppexit subroutine](Modules/ppexit) is called to exit the parallel environment.

<details><summary>Variables and external calls</summary>
The following variables are used in this routine
- my_id: the ID of the current process in the parallel environment.
- t_init_diag_0, t_init_diag_1: variables used to measure the time of initial diagnostics.
- start: the start time of the program as measured by the cpu_time subroutine.
- step, cstep: variables used to keep track of the current step in the main loop.
- time: the current time of the system.
- dt: the time step used in the simulation.
- nlend: a logical variable that indicates whether the program should exit the main loop.
- t0_step, t1_step, tc_step: variables used to measure the time of each step in the main loop.

The control subroutine calls several external subroutines:
- ppinit: initializes the parallel environment.
- daytim: prints the current date and time.
- basic_data: loads basic data specific to the simulation.
- readinputs: reads input parameters from an input file.
- auxval: calculates auxiliary values such as allocating arrays and setting the grid.
- inital: creates the initial state of the system.
- diagnose: performs diagnostics on the current state of the system.
- stepon: advances the simulation by one time step.
- tesend: sends data between processes in the parallel environment.
- endrun: performs cleanup tasks at the end of the program.
- ppexit: exits the parallel environment.
</details>