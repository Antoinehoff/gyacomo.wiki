In the context of testing the ability of a Dynamical Low Rank Approach (DLRA) to solve the gyrokinetic (GK) equation, we first perform a singular value decomposition (SVD) on the $\delta f$ GK equation in a 2D Z-pinch geometry.

## Concept and experimental algorithm

In this experiment, we aim to test the robustness of the results obtained with GYACOMO23 when we apply a singular value filtering on $N_{k_y}\times (N_pN_j)$ slices of the full moment array.

### Algorithm

The new [DLRA module](Sources/DLRA) contains the necessary routines to perform an SVD and its inverse. Its main purpose is to filter the moments singular values (SV) for each z, x, and a point using the following procedure:

1. Build a local slice $`A`$ from the full moment array at points `z`, `x`, and `a`. The slice is made 2D by compressing the Hermite and Laguerre dimensions, i.e. dim$`(A)=N_{ky}\times(N_p*N_j)`$.
2. Perform the SVD of $`A`$ using LAPACK `ZGESVD`, i.e. $`A=USV^T`$.
3. Filter the nth lowest SV in `$S$` and store them in $`S_r=(S_i \forall i<n, 0 \forall i\geq n)`$ (the number of filtered value is set by the user through the parameter `nsv_filter`).
4. Build the filtered version of our original 2D slice, $`A_r=US_rV^T`$.
5. Replace the original moments data with the filtered version, $A_r$, at the current step, resulting in a SV filtered version of the initial moments data.

This routine is performed at each Runge-Kutta (RK) step, called in the `stepon` subroutine.

### First experiments: 2D Z-pinch minimal nonlinear case

For this study, we use a minimal resolution for a Z-pinch 2D geometry test case. Specifically, we use a resolution of $(N_p\times N_j\times N_{ky}\times N_{kx}\times N_z)=3\times 3\times 64\times 25\times 1$. 
One must note that this resolution does not provide converged results, but the point here is to compare the performance between SV filtered and non filtered simulations.

<details>
<summary>Input file</summary>
 &BASIC nrun = 99999999 dt = 0.01 tmax = 500 maxruntime = 72000 job2load = -1 / &GRID pmax = 4 jmax = 2 Nx = 64 Lx = 200 Ny = 48 Ly = 60 Nz = 1 SG = .f. Nexc = 1 / &GEOMETRY geom = 'Z-pinch' q0 = 0.0 shear = 0.0 eps = 0.0 kappa = 1.0 s_kappa= 0.0 delta = 0.0 s_delta= 0.0 zeta = 0.0 s_zeta = 0.0 parallel_bc = 'shearless' shift_y= 0.0 / &OUTPUT_PAR dtsave_0d = 0.1 dtsave_1d = -1 dtsave_2d = 0.1 dtsave_3d = 1 dtsave_5d = 10 write_doubleprecision = .f. write_gamma = .t. write_hf = .t. write_phi = .t. write_Na00 = .t. write_Napj = .t. write_dens = .t. write_fvel = .t. write_temp = .t. / &MODEL_PAR LINEARITY = 'nonlinear' Na = 2 ! number of species mu_x = 1.0 mu_y = 1.0 N_HD = 4 mu_z = 0.0 HYP_V = 'hypcoll' mu_p = 0.0 mu_j = 0.0 nu = 0.1 beta = 0.0 ADIAB_E = .f. tau_e = 1.0 / &CLOSURE_PAR hierarchy_closure='truncation' !hierarchy_closure='max_degree' dmax = 2 nonlinear_closure='anti_laguerre_aliasing' !(truncation,full_sum,anti_laguerre_aliasing) nmax = 0 / &SPECIES ! ions name\_ = 'ions' tau\_ = 1.0 sigma\_= 1.0 q\_ = 1.0 k_N\_ = 2.0 k_T\_ = 0.4 / &SPECIES ! electrons name\_ = 'electrons' tau\_ = 1.0 sigma\_= 0.023338 q\_ =-1.0 k_N\_ = 2.0 k_T\_ = 0.4 / &COLLISION_PAR collision_model = 'DG' !DG/SG/PA/LD (dougherty, sugama, pitch angle, landau) GK_CO = .t. INTERSPECIES = .true. mat_file = 'gk_sugama_P_20_J_10_N_150_kpm_8.0.h5' / &INITIAL_CON INIT_OPT = 'blob' !(phi,blob) ACT_ON_MODES = 'donothing' init_background = 0.0 init_noiselvl = 0.005 iseed = 42 / &TIME_INTEGRATION_PAR numerical_scheme = 'RK4' / &DLRA nsv_filter = ??? /
</details>

##### Base case (no filtering)

The results obtained without filtering in GYACOMO23 show the following characteristics:



* The transport saturates at value around 4.
* A stable zonal mode structure grows across the box in the x direction, as observed in the base case image.
* The spectrum in kx and ky (wave numbers in x and y directions) are well contained with no pile-up, indicating a well-behaved system.
* The mode of the zonal flow saturates at a value far above the other kx values, indicating a dominant mode in the zonal flow dynamics.
* The Hermite-Laguerre spectrum (related to the polynomials used in the solver) is not monotonically decreasing with the order of the polynomials, indicating some complexity in the system behavior.
* The singular value amplitudes are stable, with the smallest one being smaller by 5 orders of magnitude than the largest ones, indicating a wide range of amplitudes in the system.

![base_Case_HF_ZF](uploads/752eafa66cb948eb3c30465ba23f1579/base_Case_HF_ZF.png) 
![SV_vs_mom_spectrum](uploads/db0dd3a9bc529bd9537f4c063cb2aa7b/SV_vs_mom_spectrum.png)



#### Filtering the two lowest SV ($`n_{filter}=2`$)

The results obtained by filtering the two lowest singular values ($n_{filter}=2$) are as follows :
* The transport stays at the same range.
* The zonal mode grows, but the period is not exactly the same as in the base case.
* The amplitude of the zonal mode is similar.
* The kx and ky spectra are well-contained with no pile-up.
* There is a broadening of the zonal mode, which corresponds to the less clear two-period zonal mode in the previous plot.
* It is difficult to detect an effect of filtering on the Hermite-Laguerre and singular value spectra.

![filter_2_HF_ZF](uploads/af32a68a49a07c09cfbfe9af70e7ba4d/filter_2_HF_ZF.png)
![filter_2_spectrum](uploads/7656eacb3dfca620d8563cccf6f50519/filter_2_spectrum.png)

We note that the SV9 and SV8 are filtered but their value is not zero here since the singular values are plot before the filtering. This means that the RK step is putting energy back into these values from the filtered array.

#### Filtering the six lowest SV ($`n_{filter}=6`$)

The results obtained by filtering the six lowest singular values ($n_{filter}=6$) are as follows :
* The transport is noisier but remains within the correct range.
* The zonal flows are unable to settle in the box, and the coherent structures do not hold for more than 50 t.u. (time units).
* The kx and ky spectra are well-contained with no pile-up.
* The small kx values do not stabilize, as seen in the bottom middle plot.
* The global energy distribution over the Hermite-Laguerre modes is preserved.
* The singular value spectrum is similar to previous cases.

![filter_6_HF_ZF](uploads/c746683537aafa45ec91e5be2572e21c/filter_6_HF_ZF.png) 
![filter_6_spectrum](uploads/6fcfcf9a73fb333e156354399df10412/filter_6_spectrum.png)



#### Conclusions
- Filtering the singular values does not significantly affect the transport value obtained in GYACOMO23, but it does impact the dynamics of the zonal flows. 
- This raises concerns about the ability of a singular value-filtered system to accurately resolve more complex cases where zonal flows are important. 
- The results show that filtering a larger number of singular values (e.g., six in this case) can lead to less coherent results compared to the base case, indicating that caution should be exercised in filtering a large number of singular values in the solver.
![transport_comp](uploads/9653716951b96806c0e465660c195d12/transport_comp.png)