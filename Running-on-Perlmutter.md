The installation is the same as the [GNU one](Installation-using-GNU). Here is the module list when Gyacomo was tested on perlmutter:

```
Currently Loaded Modules:
  1) craype-x86-milan                                7) cpe/24.07             13) cray-libsci/24.07.0
  2) libfabric/1.20.1                                8) gpu/1.0               14) PrgEnv-gnu/8.5.0      (prgenv)
  3) craype-network-ofi                              9) sqs/2.0               15) craype-accel-nvidia80 (cpe)
  4) xpmem/2.9.6-1.1_20240510205610__g087dc11fc19d  10) darshan/default       16) cray-mpich/8.1.28     (mpi)
  5) gcc-native/13.2                                11) craype/2.7.32    (c)  17) cudatoolkit/12.4      (g)
  6) perftools-base/24.07.0                         12) cray-dsmml/0.3.0      18) nccl/2.18.3-cu12      (g)

  Where:
   g:       built for GPU
   mpi:     MPI Providers
   cpe:     Cray Programming Environment Modules
   prgenv:  Programming Environment Modules
   c:       Compiler
```

The libraries cannot be obtained with `wget` but the zip files can be uploaded from the [google drive](https://drive.google.com/drive/folders/1i4Y0wetTQelufnv492J-m_ZgXDPEAk2N).

### Examples:
#### Cyclone base case
Here are the input and job script files for running a cyclone base case with kinetic electrons and multiple poloidal turns on Perlmutter:
<details>
  <summary>param.in</summary>

  ```
&BASIC
  nrun       = 99999999 ! number of time step to perform
  dt         = 0.001    ! time step (not adaptive)
  tmax       = 100      ! maximal time [c_s/R]
  maxruntime = 1800    ! maximal wallclock runtime [sec]
  job2load   = -1       ! index of the previous run to restart (-1:start a new run)
/
&GRID
  pmax   = 4            ! maximal degree of the Hermite basis (parallel velocity)
  jmax   = 2            ! maximal degree of the Laguerre basis (magnetic moment)
  Nx     = 196           ! number of points in the radial direction
  Lx     = 120          ! size of the box in the radial direction [rho_s]
  Ny     = 98           ! bumber of points in the binormal direction
  Ly     = 120          ! size of the box in the binormal direction [rho_s]
  Nz     = 48           ! number of points in the magnetic field direction
  SG     = .t.          ! use a staggered grid in z (experimental)
  Nexc   = 0           ! to fullfill the sheared boundary condition (set -1 for automatic)
/
&GEOMETRY
  geom   = 's-alpha'    ! geometry model (Z-pinch,s-alpha,miller,circular)
  q0     = 1.4          ! safety factor
  shear  = 0.8          ! magnetic shear
  eps    = 0.18         ! inverse aspect ratio
  kappa  = 1.0          ! elongation
  s_kappa= 0.0          ! elongation derivative
  delta  = 0.0          ! triangularity
  s_delta= 0.0          ! triangularity derivative
  zeta   = 0.0          ! squareness
  s_zeta = 0.0          ! squareness derivative
  parallel_bc = 'dirichlet' ! to change the type of parallel boundary condition (experimental)
  shift_y= 0.0          ! to add a shift in the parallel BC (experimental)
  Npol   = 3.0          ! set the length of the z domain (-pi N_pol < z < pi N_pol)
  PB_PHASE = .f.        ! add a phase factor to the parallel BC
/
&DIAGNOSTICS
  write_doubleprecision = .t.
  dtsave_0d = 0.1      ! period of 0D diagnostics (time traces)
  dtsave_1d = -1        ! period of 1D diagnostics (nothing)
  dtsave_2d = -1        ! period of 2D diagnostics (nothing)
  dtsave_3d = 2         ! period of 3D diagnostics (phi, Aparallel, fluid moments etc.)
  dtsave_5d = 10        ! period of 5D diagnostics (full set of GMs)
/
&MODEL
  LINEARITY = 'nonlinear' ! set if we solve the linear or nonlinear problem
  Na      = 2           ! number of species (this sets the number of species namelists to be read)
  mu_x    = 0.0         ! numerical diffusion parameter in the radial direction
  mu_y    = 0.0         ! numerical diffusion parameter in the binormal direction
  N_HD    = 4           ! degree of the numerical diffusion
  mu_z    = 0.0         ! numerical diffusion parameter in the parallel direction (fourth order only)
  HYP_V   = 'hypcoll'   ! numerical diffusion scheme in the velocity space (experimental)
  mu_p    = 0.0         ! numerical diffusion parameter in the parallel velocity (experimental)
  mu_j    = 0.0         ! numerical diffusion parameter in the magnetic moment (experimental)
  nu      = 0.05        ! collision rate, ~0.5 GENE parameter (better to use it instead of num. diff. in velocities)
  beta    = 0.001        ! plasma beta (not in percent)
  ADIAB_E = .t.         ! Use an adiabatic electron model (required if Na = 1)
/
&CLOSURE
  hierarchy_closure='truncation' ! closure scheme
  dmax = -1             ! set the maximal degree of moment to evolve (-1 evolves all th)
  nonlinear_closure='anti_laguerre_aliasing' ! set the truncation of the Laguerre convolution (truncation,full_sum,anti_laguerre_aliasing)
  nmax = -1             ! set the maximal degree in the truncation of the Laguerre convolution (experimental)
/
&SPECIES ! Defines the species a (out of Na species)
 name_ = 'ions' ! name of the species a
 tau_  = 1.0    ! temperature (Ta/Te)
 sigma_= 1.0    ! sqrt mass ratio (sqrt(ma/mi))
 q_    = 1.0    ! charge (qa/e)
 k_N_  = 2.2    ! density background gradient, grad ln N (omn in GENE)
 k_T_  = 7.0    ! temperature background gradient, grad ln T (omT in GENE)
/
&SPECIES ! defines electrons (if Na=1, not read)
 name_ = 'electrons'
 tau_  = 1.0
 sigma_= 0.023338
 q_    =-1.0
 k_N_  = 2.0
 k_T_  = 0.4
/
&COLLISION
  collision_model = 'DG'   !LB/DG/SG/PA/LD (Lenhard-Bernstein, Dougherty, Sugama, pitch angle, Landau)
  GK_CO           = .t.    ! gyrokinetic version of the collision operator (or longwavelength only)
/
&INITIAL
  INIT_OPT         = 'blob' ! initilization of the system ('phi' put noise in electrostatic, 'blob' is like 'ppj' in GENE)
/
&TIME_INTEGRATION
  numerical_scheme = 'RK4' ! numerical scheme for time integration (RK2,3,4 etc.)
/

&UNITS
n_ref = 5.0 ! Electron density  (x1e19) [m-3]
T_ref = 2.5 ! Electron temperature      [keV]
R_ref = 1.7 ! Major Radius              [m]
B_ref = 1.5 ! Magnetic field intensity  [T]
m_ref = 1   ! Ion mass                  [proton mass]
q_ref = 1   ! Ion charge                [elementary charge]
WRITE_MW = .false. ! Write in std the power output in MW
/
  ```
  
</details>


<details>
  <summary>submit.slurm</summary>

  ```
#!/bin/bash
#SBATCH -N 1
#SBATCH -C cpu
#SBATCH -q debug
#SBATCH -J gyacomo_test
#SBATCH --account m2116
#SBATCH --output std.out
#SBATCH --error err.out
#SBATCH -t 00:30:00

#run the application:
srun -n 128 --cpu_bind=cores gyacomo.exe 1 16 8
exit 0
  ```
  
</details>


#### Z-pinch entropy mode
Here are the files for an entropy mode simulation.

<details>
  <summary>params.in</summary>

```
&BASIC
  nrun       = 99999999 ! number of time step to perform
  dt         = 0.01     ! time step (not adaptive)
  tmax       = 100       ! maximal time [c_s/R]
  maxruntime = 1800    ! maximal wallclock runtime [sec]
  job2load   = -1       ! index of the previous run to restart (-1:start a new run)
/
&GRID
  pmax   = 2            ! maximal degree of the Hermite basis (parallel velocity)
  jmax   = 1            ! maximal degree of the Laguerre basis (magnetic moment)
  Nx     = 256           ! number of points in the radial direction
  Lx     = 200          ! size of the box in the radial direction [rho_s]
  Ny     = 128           ! bumber of points in the binormal direction
  Ly     = 120           ! size of the box in the binormal direction [rho_s]
  Nz     = 1            ! number of points in the magnetic field direction
  SG     = .f.          ! use a staggered grid in z (experimental)
  Nexc   = -1           ! to fullfill the sheared boundary condition (set -1 for automatic)
/
&GEOMETRY
  geom   = 'Z-pinch'    ! geometry model (Z-pinch,s-alpha,miller,circular)
  q0     = 0.0          ! safety factor
  shear  = 0.0          ! magnetic shear
  eps    = 0.0          ! inverse aspect ratio
  kappa  = 1.0          ! elongation
  s_kappa= 0.0          ! elongation derivative
  delta  = 0.0          ! triangularity
  s_delta= 0.0          ! triangularity derivative
  zeta   = 0.0          ! squareness
  s_zeta = 0.0          ! squareness derivative
  parallel_bc = 'dirichlet' ! to change the type of parallel boundary condition (experimental)
  shift_y= 0.0          ! to add a shift in the parallel BC (experimental)
  Npol   = 1.0          ! set the length of the z domain (-pi N_pol < z < pi N_pol)
/
&DIAGNOSTICS
  dtsave_0d = 0.5       ! period of 0D diagnostics (time traces)
  dtsave_1d = -1        ! period of 1D diagnostics (nothing)
  dtsave_2d = -1        ! period of 2D diagnostics (nothing)
  dtsave_3d = 1         ! period of 3D diagnostics (phi, Aparallel, fluid moments etc.)
  dtsave_5d = 10        ! period of 5D diagnostics (full set of GMs)
/
&MODEL
  LINEARITY = 'nonlinear' ! set if we solve the linear or nonlinear problem
  Na      = 2           ! number of species (this sets the number of species namelists to be read)
  mu_x    = 1.0         ! numerical diffusion parameter in the radial direction
  mu_y    = 1.0         ! numerical diffusion parameter in the binormal direction
  N_HD    = 4           ! degree of the numerical diffusion
  mu_z    = 0.0         ! numerical diffusion parameter in the parallel direction (fourth order only)
  HYP_V   = 'hypcoll'   ! numerical diffusion scheme in the velocity space (experimental)
  mu_p    = 0.0         ! numerical diffusion parameter in the parallel velocity (experimental)
  mu_j    = 0.0         ! numerical diffusion parameter in the magnetic moment (experimental)
  nu      = 0.1         ! collision rate, ~0.5 GENE parameter (better to use it instead of num. diff. in velocities)
  beta    = 0.0         ! plasma beta (not in percent)
  ADIAB_E = .f.         ! Use an adiabatic electron model (required if Na = 1)
  ADIAB_I = .f.         ! Use an adiabatic ion model (experimental)
/
&CLOSURE
  hierarchy_closure='truncation' ! closure scheme
  dmax = -1             ! set the maximal degree of moment to evolve (-1 evolves all th)
  nonlinear_closure='anti_laguerre_aliasing' ! set the truncation of the Laguerre convolution (truncation,full_sum,anti_laguerre_aliasing)
  nmax = -1             ! set the maximal degree in the truncation of the Laguerre convolution (experimental)
/
&SPECIES ! Defines the species a (out of Na species)
 name_ = 'ions' ! name of the species a
 tau_  = 1.0    ! temperature (Ta/Te)
 sigma_= 1.0    ! sqrt mass ratio (sqrt(ma/mi))
 q_    = 1.0    ! charge (qa/e)
 k_N_  = 2.0    ! density background gradient, grad ln N (omn in GENE)
 k_T_  = 0.4    ! temperature background gradient, grad ln T (omT in GENE)
/
&SPECIES ! defines electrons (if not, use ADIAB_E = true)
 ! electrons
 name_ = 'electrons'
 tau_  = 1.0
 sigma_= 0.023338
 q_    =-1.0
 k_N_  = 2.0
 k_T_  = 0.4
/
&COLLISION
  collision_model = 'DG'   !LB/DG/SG/PA/LD (Lenhard-Bernstein, Dougherty, Sugama, pitch angle, Landau)
  GK_CO           = .t.    ! gyrokinetic version of the collision operator (or longwavelength only)
/
&INITIAL
  INIT_OPT         = 'phi' ! initilization of the system ('phi' put noise in electrostatic, 'blob' is like 'ppj' in GENE)
  init_noiselvl    = 0.005 ! amplitude of the noise init (for 'phi' init only)
  iseed            = 42    ! random seed
/
&TIME_INTEGRATION
  numerical_scheme = 'RK4' ! numerical scheme for time integration (RK2,3,4 etc.)
/
```

</details>

<details>
  <summary>submit.slurm</summary>

  ```
#!/bin/bash
#SBATCH -N 1
#SBATCH -C cpu
#SBATCH -q debug
#SBATCH -J gyacomo_test
#SBATCH --account m2116
#SBATCH --output std.out
#SBATCH --error err.out
#SBATCH -t 00:30:00

#run the application:
srun -n 32 --cpu_bind=cores gyacomo.exe 1 32 1
exit 0
  ```
  
</details>

<details>
  <summary>std.out</summary>

```
 ==============================================
    ______                                     
   / ____/_  ______ __________  ____ ___  ____ 
  / / __/ / / / __ `/ ___/ __ \/ __ `__ \/ __ \
 / /_/ / /_/ / /_/ / /__/ /_/ / / / / / / /_/ /
 \____/\__, /\__,_/\___/\____/_/ /_/ /_/\____/ 
      /____/                                   
 This is the GYACOMO code
 version: v3.0.3-24-g05ce3a4-dirty                
 ==============================================
 Start time: 12/04/2025 11:37:18.242                                         
 -Reading default input file (params.in)
 -Reset kx grid according to Cyq0_x0 factor
 ------------ Parallel environment ------------
 Total number of processes:   32
 Process distribution:
 (   1,  32,   1)
 
 Process #   0  (   0,   0,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =    0
     local_nz   =    1, offset =    0
 
 Process #   1  (   0,   1,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =    3
     local_nz   =    1, offset =    0
 
 Process #   2  (   0,   2,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =    6
     local_nz   =    1, offset =    0
 
 Process #   3  (   0,   3,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =    9
     local_nz   =    1, offset =    0
 
 Process #   4  (   0,   4,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =   12
     local_nz   =    1, offset =    0
 
 Process #   5  (   0,   5,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =   15
     local_nz   =    1, offset =    0
 
 Process #   6  (   0,   6,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =   18
     local_nz   =    1, offset =    0
 
 Process #   7  (   0,   7,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =   21
     local_nz   =    1, offset =    0
 
 Process #   8  (   0,   8,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =   24
     local_nz   =    1, offset =    0
 
 Process #   9  (   0,   9,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =   27
     local_nz   =    1, offset =    0
 
 Process #  10  (   0,  10,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =   30
     local_nz   =    1, offset =    0
 
 Process #  11  (   0,  11,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =   33
     local_nz   =    1, offset =    0
 
 Process #  12  (   0,  12,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =   36
     local_nz   =    1, offset =    0
 
 Process #  13  (   0,  13,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =   39
     local_nz   =    1, offset =    0
 
 Process #  14  (   0,  14,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =   42
     local_nz   =    1, offset =    0
 
 Process #  15  (   0,  15,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =   45
     local_nz   =    1, offset =    0
 
 Process #  16  (   0,  16,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =   48
     local_nz   =    1, offset =    0
 
 Process #  17  (   0,  17,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =   51
     local_nz   =    1, offset =    0
 
 Process #  18  (   0,  18,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =   54
     local_nz   =    1, offset =    0
 
 Process #  19  (   0,  19,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =   57
     local_nz   =    1, offset =    0
 
 Process #  20  (   0,  20,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    3, offset =   60
     local_nz   =    1, offset =    0
 
 Process #  21  (   0,  21,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    2, offset =   63
     local_nz   =    1, offset =    0
 
 Process #  22  (   0,  22,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    0, offset =    0
     local_nz   =    1, offset =    0
 
 Process #  23  (   0,  23,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    0, offset =    0
     local_nz   =    1, offset =    0
 
 Process #  24  (   0,  24,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    0, offset =    0
     local_nz   =    1, offset =    0
 
 Process #  25  (   0,  25,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    0, offset =    0
     local_nz   =    1, offset =    0
 
 Process #  26  (   0,  26,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    0, offset =    0
     local_nz   =    1, offset =    0
 
 Process #  27  (   0,  27,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    0, offset =    0
     local_nz   =    1, offset =    0
 
 Process #  28  (   0,  28,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    0, offset =    0
     local_nz   =    1, offset =    0
 
 Process #  29  (   0,  29,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    0, offset =    0
     local_nz   =    1, offset =    0
 
 Process #  30  (   0,  30,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    0, offset =    0
     local_nz   =    1, offset =    0
 
 Process #  31  (   0,  31,   0)
     local_np   =    2, offset =    0
     local_nj   =    2, offset =    0
     local_nkx  =  256, offset =    0
     local_nky  =    0, offset =    0
     local_nz   =    1, offset =    0
 ----------------------------------------------
|t =     0.00| Pxi =   0.00    | Qxi =   0.00    | Pxe =   0.00    | Qxe =   0.00    |
|t =     0.50| Pxi =  0.396E-08| Qxi =  0.382E-08| Pxe =  0.396E-08| Qxe = -0.219E-07|
|t =     1.00| Pxi =  0.250E-08| Qxi =  0.206E-08| Pxe =  0.250E-08| Qxe =  0.202E-08|
|t =     1.50| Pxi =  0.178E-08| Qxi =  0.179E-08| Pxe =  0.178E-08| Qxe =  0.145E-08|
|t =     2.00| Pxi =  0.153E-08| Qxi =  0.132E-08| Pxe =  0.153E-08| Qxe =  0.805E-09|
|t =     2.50| Pxi =  0.182E-08| Qxi =  0.153E-08| Pxe =  0.182E-08| Qxe =  0.143E-08|
|t =     3.00| Pxi =  0.232E-08| Qxi =  0.184E-08| Pxe =  0.232E-08| Qxe =  0.150E-08|
|t =     3.50| Pxi =  0.323E-08| Qxi =  0.256E-08| Pxe =  0.323E-08| Qxe =  0.245E-08|
|t =     4.00| Pxi =  0.456E-08| Qxi =  0.342E-08| Pxe =  0.456E-08| Qxe =  0.297E-08|
|t =     4.50| Pxi =  0.670E-08| Qxi =  0.496E-08| Pxe =  0.670E-08| Qxe =  0.464E-08|
|t =     5.00| Pxi =  0.104E-07| Qxi =  0.765E-08| Pxe =  0.104E-07| Qxe =  0.761E-08|
|t =     5.50| Pxi =  0.158E-07| Qxi =  0.113E-07| Pxe =  0.158E-07| Qxe =  0.101E-07|
|t =     6.00| Pxi =  0.250E-07| Qxi =  0.178E-07| Pxe =  0.250E-07| Qxe =  0.172E-07|
|t =     6.50| Pxi =  0.401E-07| Qxi =  0.284E-07| Pxe =  0.401E-07| Qxe =  0.274E-07|
|t =     7.00| Pxi =  0.645E-07| Qxi =  0.449E-07| Pxe =  0.645E-07| Qxe =  0.421E-07|
|t =     7.50| Pxi =  0.105E-06| Qxi =  0.731E-07| Pxe =  0.105E-06| Qxe =  0.705E-07|
|t =     8.00| Pxi =  0.173E-06| Qxi =  0.120E-06| Pxe =  0.173E-06| Qxe =  0.115E-06|
|t =     8.50| Pxi =  0.287E-06| Qxi =  0.197E-06| Pxe =  0.287E-06| Qxe =  0.187E-06|
|t =     9.00| Pxi =  0.478E-06| Qxi =  0.326E-06| Pxe =  0.478E-06| Qxe =  0.312E-06|
|t =     9.50| Pxi =  0.801E-06| Qxi =  0.545E-06| Pxe =  0.801E-06| Qxe =  0.524E-06|
|t =    10.00| Pxi =  0.135E-05| Qxi =  0.914E-06| Pxe =  0.135E-05| Qxe =  0.874E-06|
|t =    10.50| Pxi =  0.228E-05| Qxi =  0.154E-05| Pxe =  0.228E-05| Qxe =  0.147E-05|
|t =    11.00| Pxi =  0.387E-05| Qxi =  0.260E-05| Pxe =  0.387E-05| Qxe =  0.249E-05|
|t =    11.50| Pxi =  0.660E-05| Qxi =  0.442E-05| Pxe =  0.660E-05| Qxe =  0.423E-05|
|t =    12.00| Pxi =  0.113E-04| Qxi =  0.753E-05| Pxe =  0.113E-04| Qxe =  0.721E-05|
|t =    12.50| Pxi =  0.193E-04| Qxi =  0.129E-04| Pxe =  0.193E-04| Qxe =  0.123E-04|
|t =    13.00| Pxi =  0.332E-04| Qxi =  0.220E-04| Pxe =  0.332E-04| Qxe =  0.211E-04|
|t =    13.50| Pxi =  0.572E-04| Qxi =  0.379E-04| Pxe =  0.572E-04| Qxe =  0.363E-04|
|t =    14.00| Pxi =  0.988E-04| Qxi =  0.653E-04| Pxe =  0.988E-04| Qxe =  0.625E-04|
|t =    14.50| Pxi =  0.171E-03| Qxi =  0.113E-03| Pxe =  0.171E-03| Qxe =  0.108E-03|
|t =    15.00| Pxi =  0.297E-03| Qxi =  0.195E-03| Pxe =  0.297E-03| Qxe =  0.187E-03|
|t =    15.50| Pxi =  0.515E-03| Qxi =  0.338E-03| Pxe =  0.515E-03| Qxe =  0.323E-03|
|t =    16.00| Pxi =  0.897E-03| Qxi =  0.587E-03| Pxe =  0.897E-03| Qxe =  0.562E-03|
|t =    16.50| Pxi =  0.156E-02| Qxi =  0.102E-02| Pxe =  0.156E-02| Qxe =  0.977E-03|
|t =    17.00| Pxi =  0.273E-02| Qxi =  0.178E-02| Pxe =  0.273E-02| Qxe =  0.170E-02|
|t =    17.50| Pxi =  0.477E-02| Qxi =  0.310E-02| Pxe =  0.477E-02| Qxe =  0.297E-02|
|t =    18.00| Pxi =  0.834E-02| Qxi =  0.542E-02| Pxe =  0.834E-02| Qxe =  0.518E-02|
|t =    18.50| Pxi =  0.146E-01| Qxi =  0.947E-02| Pxe =  0.146E-01| Qxe =  0.907E-02|
|t =    19.00| Pxi =  0.256E-01| Qxi =  0.166E-01| Pxe =  0.256E-01| Qxe =  0.159E-01|
|t =    19.50| Pxi =  0.449E-01| Qxi =  0.291E-01| Pxe =  0.449E-01| Qxe =  0.278E-01|
|t =    20.00| Pxi =  0.788E-01| Qxi =  0.509E-01| Pxe =  0.788E-01| Qxe =  0.488E-01|
|t =    20.50| Pxi =  0.138    | Qxi =  0.893E-01| Pxe =  0.138    | Qxe =  0.855E-01|
|t =    21.00| Pxi =  0.243    | Qxi =  0.156    | Pxe =  0.243    | Qxe =  0.150    |
|t =    21.50| Pxi =  0.425    | Qxi =  0.273    | Pxe =  0.425    | Qxe =  0.262    |
|t =    22.00| Pxi =  0.740    | Qxi =  0.476    | Pxe =  0.740    | Qxe =  0.457    |
|t =    22.50| Pxi =   1.28    | Qxi =  0.823    | Pxe =   1.28    | Qxe =  0.791    |
|t =    23.00| Pxi =   2.19    | Qxi =   1.41    | Pxe =   2.19    | Qxe =   1.36    |
|t =    23.50| Pxi =   3.69    | Qxi =   2.37    | Pxe =   3.69    | Qxe =   2.29    |
|t =    24.00| Pxi =   6.06    | Qxi =   3.87    | Pxe =   6.06    | Qxe =   3.78    |
|t =    24.50| Pxi =   9.44    | Qxi =   6.03    | Pxe =   9.44    | Qxe =   5.98    |
|t =    25.00| Pxi =   13.1    | Qxi =   8.33    | Pxe =   13.1    | Qxe =   8.55    |
|t =    25.50| Pxi =   14.6    | Qxi =   9.03    | Pxe =   14.6    | Qxe =   9.75    |
|t =    26.00| Pxi =   13.7    | Qxi =   7.61    | Pxe =   13.7    | Qxe =   8.33    |
|t =    26.50| Pxi =   11.0    | Qxi =   4.86    | Pxe =   11.0    | Qxe =   5.00    |
|t =    27.00| Pxi =   7.85    | Qxi =   2.60    | Pxe =   7.85    | Qxe =   2.84    |
|t =    27.50| Pxi =   4.75    | Qxi =  0.320    | Pxe =   4.75    | Qxe =  0.244    |
|t =    28.00| Pxi =   3.74    | Qxi = -0.833E-01| Pxe =   3.74    | Qxe = -0.828    |
|t =    28.50| Pxi =   3.25    | Qxi =  0.455    | Pxe =   3.25    | Qxe = -0.777    |
|t =    29.00| Pxi =   3.28    | Qxi =   1.45    | Pxe =   3.28    | Qxe = -0.348    |
|t =    29.50| Pxi =   3.10    | Qxi =   1.68    | Pxe =   3.10    | Qxe =  0.440    |
|t =    30.00| Pxi =   2.99    | Qxi =   1.16    | Pxe =   2.99    | Qxe =   1.17    |
|t =    30.50| Pxi =   2.81    | Qxi =  0.905    | Pxe =   2.81    | Qxe =  0.821    |
|t =    31.00| Pxi =   2.83    | Qxi =   1.07    | Pxe =   2.83    | Qxe =  0.697    |
|t =    31.50| Pxi =   3.16    | Qxi =   1.40    | Pxe =   3.16    | Qxe =   1.35    |
|t =    32.00| Pxi =   3.20    | Qxi =   1.16    | Pxe =   3.20    | Qxe =   1.55    |
|t =    32.50| Pxi =   3.24    | Qxi =  0.983    | Pxe =   3.24    | Qxe =   1.31    |
|t =    33.00| Pxi =   3.63    | Qxi =   1.56    | Pxe =   3.63    | Qxe =   1.75    |
|t =    33.50| Pxi =   3.85    | Qxi =   1.99    | Pxe =   3.85    | Qxe =   1.79    |
|t =    34.00| Pxi =   3.85    | Qxi =   1.91    | Pxe =   3.85    | Qxe =   1.23    |
|t =    34.50| Pxi =   3.69    | Qxi =   1.60    | Pxe =   3.69    | Qxe =   1.25    |
|t =    35.00| Pxi =   4.02    | Qxi =   1.78    | Pxe =   4.02    | Qxe =   1.70    |
|t =    35.50| Pxi =   4.39    | Qxi =   2.02    | Pxe =   4.39    | Qxe =   1.79    |
|t =    36.00| Pxi =   4.21    | Qxi =   1.84    | Pxe =   4.21    | Qxe =   1.79    |
|t =    36.50| Pxi =   4.00    | Qxi =   1.87    | Pxe =   4.00    | Qxe =   1.47    |
|t =    37.00| Pxi =   3.81    | Qxi =   1.82    | Pxe =   3.81    | Qxe =  0.905    |
|t =    37.50| Pxi =   4.06    | Qxi =   1.99    | Pxe =   4.06    | Qxe =   1.02    |
|t =    38.00| Pxi =   4.81    | Qxi =   2.23    | Pxe =   4.81    | Qxe =   1.98    |
|t =    38.50| Pxi =   5.04    | Qxi =   2.02    | Pxe =   5.04    | Qxe =   2.46    |
|t =    39.00| Pxi =   4.88    | Qxi =   1.74    | Pxe =   4.88    | Qxe =   1.72    |
|t =    39.50| Pxi =   5.09    | Qxi =   2.19    | Pxe =   5.09    | Qxe =   1.56    |
|t =    40.00| Pxi =   5.27    | Qxi =   2.58    | Pxe =   5.27    | Qxe =   2.26    |
|t =    40.50| Pxi =   5.46    | Qxi =   2.43    | Pxe =   5.46    | Qxe =   3.00    |
|t =    41.00| Pxi =   5.44    | Qxi =   1.99    | Pxe =   5.44    | Qxe =   3.09    |
|t =    41.50| Pxi =   5.27    | Qxi =   2.20    | Pxe =   5.27    | Qxe =   3.05    |
|t =    42.00| Pxi =   4.92    | Qxi =   2.64    | Pxe =   4.92    | Qxe =   2.09    |
|t =    42.50| Pxi =   4.39    | Qxi =   2.37    | Pxe =   4.39    | Qxe =   1.02    |
|t =    43.00| Pxi =   4.44    | Qxi =   2.11    | Pxe =   4.44    | Qxe =   1.23    |
|t =    43.50| Pxi =   4.60    | Qxi =   1.38    | Pxe =   4.60    | Qxe =   2.17    |
|t =    44.00| Pxi =   4.50    | Qxi =   1.24    | Pxe =   4.50    | Qxe =   1.85    |
|t =    44.50| Pxi =   4.20    | Qxi =   1.49    | Pxe =   4.20    | Qxe =   1.38    |
|t =    45.00| Pxi =   4.12    | Qxi =   1.87    | Pxe =   4.12    | Qxe =   1.75    |
|t =    45.50| Pxi =   4.26    | Qxi =   2.27    | Pxe =   4.26    | Qxe =   1.27    |
|t =    46.00| Pxi =   4.22    | Qxi =   2.34    | Pxe =   4.22    | Qxe =   1.90    |
|t =    46.50| Pxi =   4.21    | Qxi =   1.89    | Pxe =   4.21    | Qxe =   1.77    |
|t =    47.00| Pxi =   4.14    | Qxi =   1.76    | Pxe =   4.14    | Qxe =   1.42    |
|t =    47.50| Pxi =   3.93    | Qxi =   1.35    | Pxe =   3.93    | Qxe =   1.05    |
|t =    48.00| Pxi =   4.11    | Qxi =   1.43    | Pxe =   4.11    | Qxe =   1.60    |
|t =    48.50| Pxi =   4.44    | Qxi =   1.95    | Pxe =   4.44    | Qxe =   1.85    |
|t =    49.00| Pxi =   4.55    | Qxi =   2.46    | Pxe =   4.55    | Qxe =   1.62    |
|t =    49.50| Pxi =   4.58    | Qxi =   2.53    | Pxe =   4.58    | Qxe =   1.67    |
|t =    50.00| Pxi =   4.77    | Qxi =   2.27    | Pxe =   4.77    | Qxe =   1.75    |
|t =    50.50| Pxi =   4.89    | Qxi =   1.84    | Pxe =   4.89    | Qxe =   1.57    |
|t =    51.00| Pxi =   4.92    | Qxi =   1.42    | Pxe =   4.92    | Qxe =   1.62    |
|t =    51.50| Pxi =   4.90    | Qxi =   1.35    | Pxe =   4.90    | Qxe =   2.85    |
|t =    52.00| Pxi =   5.34    | Qxi =   2.04    | Pxe =   5.34    | Qxe =   3.71    |
|t =    52.50| Pxi =   5.53    | Qxi =   2.79    | Pxe =   5.53    | Qxe =   2.92    |
|t =    53.00| Pxi =   5.40    | Qxi =   2.69    | Pxe =   5.40    | Qxe =   1.91    |
|t =    53.50| Pxi =   5.05    | Qxi =   1.77    | Pxe =   5.05    | Qxe =   2.38    |
|t =    54.00| Pxi =   5.08    | Qxi =   1.45    | Pxe =   5.08    | Qxe =   2.84    |
|t =    54.50| Pxi =   5.56    | Qxi =   2.38    | Pxe =   5.56    | Qxe =   2.58    |
|t =    55.00| Pxi =   6.05    | Qxi =   3.81    | Pxe =   6.05    | Qxe =   2.07    |
|t =    55.50| Pxi =   6.11    | Qxi =   4.14    | Pxe =   6.11    | Qxe =   2.00    |
|t =    56.00| Pxi =   5.78    | Qxi =   2.78    | Pxe =   5.78    | Qxe =   2.98    |
|t =    56.50| Pxi =   5.77    | Qxi =   1.94    | Pxe =   5.77    | Qxe =   3.20    |
|t =    57.00| Pxi =   6.05    | Qxi =   2.48    | Pxe =   6.05    | Qxe =   2.86    |
|t =    57.50| Pxi =   5.60    | Qxi =   1.84    | Pxe =   5.60    | Qxe =   2.08    |
|t =    58.00| Pxi =   5.14    | Qxi =   1.84    | Pxe =   5.14    | Qxe =   2.21    |
|t =    58.50| Pxi =   5.22    | Qxi =   2.67    | Pxe =   5.22    | Qxe =   2.23    |
|t =    59.00| Pxi =   5.40    | Qxi =   2.81    | Pxe =   5.40    | Qxe =   1.47    |
|t =    59.50| Pxi =   5.30    | Qxi =   2.57    | Pxe =   5.30    | Qxe =   1.29    |
|t =    60.00| Pxi =   4.86    | Qxi =   2.51    | Pxe =   4.86    | Qxe =   1.79    |
|t =    60.50| Pxi =   4.26    | Qxi =   1.87    | Pxe =   4.26    | Qxe =   1.18    |
|t =    61.00| Pxi =   3.85    | Qxi =   1.39    | Pxe =   3.85    | Qxe =   1.73    |
|t =    61.50| Pxi =   4.13    | Qxi =   1.55    | Pxe =   4.13    | Qxe =   2.52    |
|t =    62.00| Pxi =   4.42    | Qxi =   1.83    | Pxe =   4.42    | Qxe =   2.06    |
|t =    62.50| Pxi =   4.50    | Qxi =   1.77    | Pxe =   4.50    | Qxe =   1.49    |
|t =    63.00| Pxi =   3.90    | Qxi =  0.985    | Pxe =   3.90    | Qxe =   1.01    |
|t =    63.50| Pxi =   3.56    | Qxi =   1.08    | Pxe =   3.56    | Qxe =  0.698    |
|t =    64.00| Pxi =   3.54    | Qxi =   1.53    | Pxe =   3.54    | Qxe =  0.977    |
|t =    64.50| Pxi =   3.59    | Qxi =   1.66    | Pxe =   3.59    | Qxe =   1.24    |
|t =    65.00| Pxi =   3.74    | Qxi =   2.23    | Pxe =   3.74    | Qxe =   1.26    |
|t =    65.50| Pxi =   3.76    | Qxi =   2.09    | Pxe =   3.76    | Qxe =   1.51    |
|t =    66.00| Pxi =   3.93    | Qxi =   1.71    | Pxe =   3.93    | Qxe =   2.62    |
|t =    66.50| Pxi =   3.86    | Qxi =   1.10    | Pxe =   3.86    | Qxe =   2.42    |
|t =    67.00| Pxi =   3.66    | Qxi =   1.17    | Pxe =   3.66    | Qxe =   1.74    |
|t =    67.50| Pxi =   3.51    | Qxi =   1.29    | Pxe =   3.51    | Qxe =   1.43    |
|t =    68.00| Pxi =   3.78    | Qxi =   1.84    | Pxe =   3.78    | Qxe =   2.39    |
|t =    68.50| Pxi =   4.23    | Qxi =   2.29    | Pxe =   4.23    | Qxe =   2.85    |
|t =    69.00| Pxi =   4.20    | Qxi =   2.43    | Pxe =   4.20    | Qxe =   1.63    |
|t =    69.50| Pxi =   3.88    | Qxi =   2.28    | Pxe =   3.88    | Qxe =  0.659    |
|t =    70.00| Pxi =   3.62    | Qxi =   1.90    | Pxe =   3.62    | Qxe = -0.605E-01|
|t =    70.50| Pxi =   3.67    | Qxi =   1.77    | Pxe =   3.67    | Qxe =   1.18    |
|t =    71.00| Pxi =   3.83    | Qxi =   1.79    | Pxe =   3.83    | Qxe =   1.64    |
|t =    71.50| Pxi =   3.95    | Qxi =   2.10    | Pxe =   3.95    | Qxe =   2.43    |
|t =    72.00| Pxi =   4.04    | Qxi =   2.28    | Pxe =   4.04    | Qxe =   2.25    |
|t =    72.50| Pxi =   4.10    | Qxi =   2.22    | Pxe =   4.10    | Qxe =   1.90    |
|t =    73.00| Pxi =   3.95    | Qxi =   1.75    | Pxe =   3.95    | Qxe =   2.00    |
|t =    73.50| Pxi =   3.82    | Qxi =   1.04    | Pxe =   3.82    | Qxe =   1.84    |
|t =    74.00| Pxi =   3.71    | Qxi =  0.942    | Pxe =   3.71    | Qxe =   1.66    |
|t =    74.50| Pxi =   3.65    | Qxi =   1.38    | Pxe =   3.65    | Qxe =   1.78    |
|t =    75.00| Pxi =   3.75    | Qxi =   1.69    | Pxe =   3.75    | Qxe =   1.81    |
|t =    75.50| Pxi =   3.71    | Qxi =   1.74    | Pxe =   3.71    | Qxe =   1.60    |
|t =    76.00| Pxi =   3.76    | Qxi =   1.98    | Pxe =   3.76    | Qxe =   1.52    |
|t =    76.50| Pxi =   3.61    | Qxi =   2.04    | Pxe =   3.61    | Qxe =   1.57    |
|t =    77.00| Pxi =   3.70    | Qxi =   2.18    | Pxe =   3.70    | Qxe =   1.94    |
|t =    77.50| Pxi =   3.84    | Qxi =   2.21    | Pxe =   3.84    | Qxe =   1.77    |
|t =    78.00| Pxi =   4.07    | Qxi =   2.29    | Pxe =   4.07    | Qxe =   1.67    |
|t =    78.50| Pxi =   3.87    | Qxi =   1.63    | Pxe =   3.87    | Qxe =   2.16    |
|t =    79.00| Pxi =   3.43    | Qxi =  0.974    | Pxe =   3.43    | Qxe =   1.64    |
|t =    79.50| Pxi =   3.46    | Qxi =   1.36    | Pxe =   3.46    | Qxe =   1.48    |
|t =    80.00| Pxi =   3.56    | Qxi =   1.84    | Pxe =   3.56    | Qxe =   2.16    |
|t =    80.50| Pxi =   3.64    | Qxi =   1.84    | Pxe =   3.64    | Qxe =   1.97    |
|t =    81.00| Pxi =   3.21    | Qxi =   1.56    | Pxe =   3.21    | Qxe =   1.70    |
|t =    81.50| Pxi =   3.30    | Qxi =   1.67    | Pxe =   3.30    | Qxe =   2.31    |
|t =    82.00| Pxi =   3.34    | Qxi =   1.23    | Pxe =   3.34    | Qxe =   2.28    |
|t =    82.50| Pxi =   3.19    | Qxi =   1.03    | Pxe =   3.19    | Qxe =   1.77    |
|t =    83.00| Pxi =   3.02    | Qxi =   1.08    | Pxe =   3.02    | Qxe =   1.04    |
|t =    83.50| Pxi =   3.08    | Qxi =   1.17    | Pxe =   3.08    | Qxe =  0.926    |
|t =    84.00| Pxi =   2.99    | Qxi =  0.971    | Pxe =   2.99    | Qxe =   1.20    |
|t =    84.50| Pxi =   2.91    | Qxi =  0.595    | Pxe =   2.91    | Qxe =   1.78    |
|t =    85.00| Pxi =   3.03    | Qxi =  0.910    | Pxe =   3.03    | Qxe =   1.82    |
|t =    85.50| Pxi =   2.96    | Qxi =   1.20    | Pxe =   2.96    | Qxe =   1.50    |
|t =    86.00| Pxi =   2.98    | Qxi =   1.36    | Pxe =   2.98    | Qxe =   1.37    |
|t =    86.50| Pxi =   3.10    | Qxi =   1.58    | Pxe =   3.10    | Qxe =   1.59    |
|t =    87.00| Pxi =   3.02    | Qxi =   1.40    | Pxe =   3.02    | Qxe =   1.52    |
|t =    87.50| Pxi =   2.94    | Qxi =   1.11    | Pxe =   2.94    | Qxe =   1.52    |
|t =    88.00| Pxi =   2.81    | Qxi =  0.943    | Pxe =   2.81    | Qxe =   1.04    |
|t =    88.50| Pxi =   2.79    | Qxi =   1.11    | Pxe =   2.79    | Qxe =   1.20    |
|t =    89.00| Pxi =   2.69    | Qxi =   1.64    | Pxe =   2.69    | Qxe =   1.16    |
|t =    89.50| Pxi =   2.96    | Qxi =   2.02    | Pxe =   2.96    | Qxe =   1.02    |
|t =    90.00| Pxi =   3.19    | Qxi =   1.82    | Pxe =   3.19    | Qxe =  0.577    |
|t =    90.50| Pxi =   2.80    | Qxi =  0.911    | Pxe =   2.80    | Qxe =  0.836    |
|t =    91.00| Pxi =   2.29    | Qxi =  0.339    | Pxe =   2.29    | Qxe =   1.11    |
|t =    91.50| Pxi =   2.38    | Qxi =  0.482    | Pxe =   2.38    | Qxe =   1.85    |
|t =    92.00| Pxi =   2.60    | Qxi =  0.629    | Pxe =   2.60    | Qxe =   2.07    |
|t =    92.50| Pxi =   2.79    | Qxi =   1.12    | Pxe =   2.79    | Qxe =   1.99    |
|t =    93.00| Pxi =   2.79    | Qxi =   1.44    | Pxe =   2.79    | Qxe =   1.33    |
|t =    93.50| Pxi =   2.53    | Qxi =   1.14    | Pxe =   2.53    | Qxe =  0.831    |
|t =    94.00| Pxi =   2.50    | Qxi =   1.12    | Pxe =   2.50    | Qxe =   1.22    |
|t =    94.50| Pxi =   2.62    | Qxi =   1.03    | Pxe =   2.62    | Qxe =  0.793    |
|t =    95.00| Pxi =   2.72    | Qxi =   1.20    | Pxe =   2.72    | Qxe =  0.863    |
|t =    95.50| Pxi =   2.83    | Qxi =   1.75    | Pxe =   2.83    | Qxe =   1.41    |
|t =    96.00| Pxi =   2.81    | Qxi =   1.30    | Pxe =   2.81    | Qxe =   1.70    |
|t =    96.50| Pxi =   2.76    | Qxi =  0.819    | Pxe =   2.76    | Qxe =   1.38    |
|t =    97.00| Pxi =   2.78    | Qxi =  0.846    | Pxe =   2.78    | Qxe =   1.37    |
|t =    97.50| Pxi =   2.79    | Qxi =   1.07    | Pxe =   2.79    | Qxe =   1.65    |
|t =    98.00| Pxi =   2.88    | Qxi =   1.20    | Pxe =   2.88    | Qxe =   1.91    |
|t =    98.50| Pxi =   3.06    | Qxi =   1.52    | Pxe =   3.06    | Qxe =   2.01    |
|t =    99.00| Pxi =   2.93    | Qxi =   1.72    | Pxe =   2.93    | Qxe =   1.62    |
|t =    99.50| Pxi =   2.74    | Qxi =   1.68    | Pxe =   2.74    | Qxe =  0.922    |
|t =   100.00| Pxi =   2.79    | Qxi =   1.36    | Pxe =   2.79    | Qxe =   1.24    |
 TMAX reached
 CPU Time =            4 [min]          59 [s]
 (   298.74001000000004      [s])
 Saving last state
 Normal exit
 Finish time: 12/04/2025 11:42:54.361                                         
```

</details>
