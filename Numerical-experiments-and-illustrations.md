This page groups various experiments conducted with the **Gyacomo** code to illustrate its implemented features and capabilities.

---

## Algorithmic Experiments and Comparisons

### Singular Value Filtering
- This [page](Singular-values-filtering) examines the **singular value spectrum** in Z-pinch turbulence simulations using the [DLRA module](Sources/DLRA).  
- It demonstrates the effect of filtering the lowest singular value at each time step using **SVD from LAPACK**, and its impact on turbulence.

### Parallel Spatial Diffusion and Staggered Grid
- This [page](Staggered-grid) highlights the benefits of utilizing a **staggered grid** in `$z$`, the spatial direction aligned with the magnetic field.  
- The comparison is performed using **basic CBC simulations** (run with `sh new_prob.sh`) by analyzing the effect of:  
  - No diffusion  
  - Numerical diffusion  
  - Staggered grid representation in the `$z$` direction.

---

## Performance Analysis and Optimization

### Gyacomo 2023 Rewriting
- This [page](Gyacomo-23-version) details the improvements made to the **Gyacomo code** during the 2023 rewrite.  
- It provides a quantitative comparison of performance before and after the rewrite, and explains the changes implemented.

### MPI Parallel Performance Analysis
- In this [page](Parallel-performance-analysis), we analyze **MPI parallel performance** to offer insights into selecting an optimal **process distribution**.

### Optimization of the `$z$`-Gradient Routine
- This [page](Optimization-of-the-z-gradient-routine) presents the optimizations applied to the **parallel gradient computation routine** in the `$z$` direction.

---

This improved structure enhances readability, ensuring users can easily navigate and understand the key features and experiments associated with the **Gyacomo** code. Let me know if further refinements are needed!