In the context of testing the ability of a DLRA to solve the gyrokinetic equation, we test first a singular value decomposition on the $`\delta f`$ GK equation in a 2D Z-pinch geometry.

## Concept and experimental algorithm
In this experiment, we test the robustness of the results obtained with GYACOMO23 when we perform a singular value filtering on $`N_{k_y}\times (N_pN_j)`$ slices of the full moment array.
### Algorithm
The new module (`DLRA_mod.F90`)[Sources DLRA] contains the routines necessary to perform an SVD and its inverse. It contains t
