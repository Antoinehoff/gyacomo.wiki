#### DLRA Module

This module provides routines for performing singular value decomposition (SVD) on complex matrices using the LAPACK library. The module contains three subroutines: `init_DLRA`, `filter_sv_moments_ky_pj`, and `test_SVD`.

It introduces a new user paramter, `nsv_filter`, that defines how many singular values have to be filtered before rebuilding the moment array at each RK substep.

### Subroutine: `init_DLRA(m_, n_)`

This subroutine initializes the DLRA module by allocating memory for input and output matrices used in the SVD computation. It takes two integer arguments, m\_ and n\_, which represent the dimensions of the input matrix. It reads additional input from a namelist file and sets up the necessary variables for SVD computation, such as buffer matrices, basis matrices, and workspace arrays.

### Subroutine: `filter_sv_moments_ky_pj`

This subroutine performs the SVD computation on a (ky,pj) 2D slice of the moment array using the LAPACK routine CGESVD or ZGESVD depending on the precision of the data and rebuild the 2D array from it. Using `nsv_filter`, it is possible to filter a given number of singular values starting from the smallest before rebuilding the 2D array.

### Subroutine: `test_SVD`

This subroutine tests the SVD computation by comparing the computed singular values and basis matrices with reference values. It takes no arguments. The subroutine performs various tests, such as checking the accuracy of the computed results and comparing them with reference values, and prints the test results to the standard output.

Note: this module has for only purpose to test DLRA application to GK systems and is not meant to generate extensive results nor improve the performance (see [Test of singular values filtering](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Numerical-experiments-and-illustrations/Singular-values-filtering))