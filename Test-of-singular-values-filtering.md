In the context of testing the ability of a DLRA to solve the gyrokinetic equation, we test first a singular value decomposition on the $`\delta f`$ GK equation in a 2D Z-pinch geometry.

## Concept and experimental algorithm

In this experiment, we test the robustness of the results obtained with GYACOMO23 when we perform a singular value filtering on $`N_{k_y}\times (N_pN_j)`$ slices of the full moment array.

### Algorithm

The new [DLRA module](Sources/DLRA) contains the routines necessary to perform an SVD and its inverse. In particular, its main purpose is to filter the moments SVD for each `z`, `x`, and `a` points following the  procedure :

1. Build a local slice $`A`$ from the full moment array at points `z`, `x`, and `a`. The slice is made 2D by compressing the Hermite and Laguerre dimensions, i.e. dim$`(A)=N_{ky}\times(N_p*N_j)`$.
2. Perform the SVD of $`A`$ using LAPACK `ZGESVD`, i.e. $`A=USV^T`$.
3. Filter the nth lowest singular values in `$S$` and store it in $`S_r=(S_i \forall i<n, 0 \forall i\geq n)`$ (the number of filtered value is set by the user through the parameter `nsv_filter`).
4. Build the filtered version of our original 2D slice, $`A_r=US_rV^T`$.
5. Put $`A_r`$ in the moments array at the current step, resulting in a SVD filtered version of the initial moments data.

This routine is done at each RK step (called in the `stepon` subroutine).

### First experiments: 2D Z-pinch minimal nonlinear case
For this study we use a minimal resolution for a Z-pinch 2D geometry testcase. In particular we use a resolution of $`(N_p\times N_j\times N_{ky}\times N_{kx}\times N_z)=3\times 3\times 64\times 25\times 1`$.
<details><summary>Input file</summary>
&BASIC
  nrun       = 99999999
  dt         = 0.01
  tmax       = 500
  maxruntime = 72000
  job2load   = -1
/
&GRID
  pmax   = 4
  jmax   = 2
  Nx     = 64
  Lx     = 200
  Ny     = 48
  Ly     = 60
  Nz     = 1
  SG     = .f.
  Nexc   = 1
/
&GEOMETRY
  geom   = 'Z-pinch'
  q0     = 0.0
  shear  = 0.0 
  eps    = 0.0
  kappa  = 1.0
  s_kappa= 0.0
  delta  = 0.0
  s_delta= 0.0
  zeta   = 0.0
  s_zeta = 0.0
  parallel_bc = 'shearless'
  shift_y= 0.0
/
&OUTPUT_PAR
  dtsave_0d = 0.1
  dtsave_1d = -1
  dtsave_2d = 0.1
  dtsave_3d = 1
  dtsave_5d = 10
  write_doubleprecision = .f.
  write_gamma = .t.
  write_hf    = .t.
  write_phi   = .t.
  write_Na00  = .t.
  write_Napj  = .t.
  write_dens  = .t.
  write_fvel  = .t.
  write_temp  = .t.
/
&MODEL_PAR
  LINEARITY = 'nonlinear'
  Na      = 2 ! number of species
  mu_x    = 1.0
  mu_y    = 1.0
  N_HD    = 4
  mu_z    = 0.0
  HYP_V   = 'hypcoll'
  mu_p    = 0.0
  mu_j    = 0.0
  nu      = 0.1
  beta    = 0.0
  ADIAB_E = .f.
  tau_e   = 1.0
/
&CLOSURE_PAR
  hierarchy_closure='truncation'
  !hierarchy_closure='max_degree'
  dmax = 2
  nonlinear_closure='anti_laguerre_aliasing' !(truncation,full_sum,anti_laguerre_aliasing)
  nmax = 0
/
&SPECIES
 ! ions
 name_ = 'ions'
 tau_  = 1.0
 sigma_= 1.0
 q_    = 1.0
 k_N_  = 2.0
 k_T_  = 0.4
/
&SPECIES
 ! electrons
 name_ = 'electrons'
 tau_  = 1.0
 sigma_= 0.023338
 q_    =-1.0
 k_N_  = 2.0
 k_T_  = 0.4
/
&COLLISION_PAR
  collision_model = 'DG' !DG/SG/PA/LD (dougherty, sugama, pitch angle, landau)
  GK_CO           = .t.
  INTERSPECIES    = .true.
  mat_file       = 'gk_sugama_P_20_J_10_N_150_kpm_8.0.h5'
/
&INITIAL_CON
  INIT_OPT         = 'blob' !(phi,blob)
  ACT_ON_MODES     = 'donothing'
  init_background  = 0.0
  init_noiselvl    = 0.005
  iseed            = 42
/
&TIME_INTEGRATION_PAR
  numerical_scheme = 'RK4'
/
&DLRA
  nsv_filter = ???
/
</details>

##### Base case (no filtering) 
Without filtering, GYACOMO23 provides the following results
![base_Case_HF_ZF](uploads/752eafa66cb948eb3c30465ba23f1579/base_Case_HF_ZF.png)
![SV_vs_mom_spectrum](uploads/db0dd3a9bc529bd9537f4c063cb2aa7b/SV_vs_mom_spectrum.png)

#### Filtering the two lowest SV ($`n_{filter}=2`$)

![filter_2_HF_ZF](uploads/af32a68a49a07c09cfbfe9af70e7ba4d/filter_2_HF_ZF.png)
![filter_2_spectrum](uploads/7656eacb3dfca620d8563cccf6f50519/filter_2_spectrum.png)

#### Filtering the six lowest SV ($`n_{filter}=6`$)

![filter_6_HF_ZF](uploads/c746683537aafa45ec91e5be2572e21c/filter_6_HF_ZF.png)
![filter_6_spectrum](uploads/6fcfcf9a73fb333e156354399df10412/filter_6_spectrum.png)