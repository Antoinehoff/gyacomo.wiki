This module provides the routines necessary for initializing data arrays, allocating space, performing Fourier Transforms, computing the Poisson bracket, and finalizing plans. It uses MPI and fftw3 libraries for performing parallel Fourier Transform computations.

#### Functions

The following functions are available in this module:

- `init_grid_distr_and_plans(Nx, Ny)`: This function initializes the arrays used in Fourier Transforms, allocates space for them, and creates plans for the forward and backward FFT. The input parameters Nx and Ny define the size of the arrays in x and y directions.
- `poisson_bracket_and_sum(F\\\_, G\\\_,sum_real\\\_)`: This function computes the Poisson bracket of the input fields F and G in Fourier space using convolution theorem and sums the result in real space.
- `convolve_and_add(f\\\_, g\\\_, h\\\_)`: This function computes the convolution of input fields f and g, sums the result to the input field h, and returns the result in h.
- `finalize_plans()`: This function cleans up the plans and deallocates the data arrays.

#### Data Types

This module contains three types of data.

**Arrays:**

* `real_data_f`: A two-dimensional real array used for storing the input field F in real space.
* `real_data_g`: A two-dimensional real array used for storing the input field G in real space.
* `bracket_sum_r`: A two-dimensional real array used for storing the result of the Poisson bracket computation in real space.
* `cmpx_data_f`: A two-dimensional complex array used for storing the input field F in Fourier space.
* `cmpx_data_g`: A two-dimensional complex array used for storing the input field G in Fourier space.
* `bracket_sum_c`: A two-dimensional complex array used for storing the result of the Poisson bracket computation in Fourier space.

**Plan Variables:**

* `planf`: An out-of-place forward FFT plan.
* `planb`: An out-of-place backward FFT plan.

**Pointers:**

* `cdatar_f`: A pointer to `real_data_f`.
* `cdatar_g`: A pointer to `real_data_g`.
* `cdatar_c`: A pointer to `bracket_sum_r`.
* `cdatac_f`: A pointer to `cmpx_data_f`.
* `cdatac_g`: A pointer to `cmpx_data_g`.
* `cdatac_c`: A pointer to `bracket_sum_c`.

**Dependencies:**

* [prec_const](Sources/prec_const)
* [grid](Sources/grid).
* [basic](Sources/basic)
* `fftw3-mpi.f03`: This module provides the necessary functions for performing parallel FFT computations using MPI.