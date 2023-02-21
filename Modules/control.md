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

1. Perform final diagnostics by calling the [diagnose subroutine](Modules/diagnose) with an argument of -1 to indicate that the final diagnostics are being performed.
2. End the run by calling the [endrun subroutine](Modules/endrun).
At the end of the program, the [ppexit subroutine](Modules/ppexit) is called to exit the parallel environment.
