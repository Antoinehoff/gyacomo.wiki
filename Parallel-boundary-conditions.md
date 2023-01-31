# Parallel boundary conditions

\
Based on the value of the input parameter`parallel_bc` (see [geometry module](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Modules/geometry)), GYACOMO sets the following parallel boundary condition for the shifted radial modes (kx_shift=2pi ky shear Npol) modes at the end of the parallel domain (z=+/-Npol\*pi)

### Example of maps ('x' means connected to 0 value)

The following tables are set by the `set_ikx_zBC_map` and stored in the `ikx_zBC_L` and `ikx_zBC_R` tables.

#### Dirichlet connection map BC of the RIGHT boundary (z=pi\*Npol-dz)

|  | kx = 0 | kx = 0.1 | kx = 0.2 | kx = 0.3 | kx = -0.2 | kx = -0.1 |
|--|--------|----------|----------|----------|-----------|-----------|
| ky = 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| ky = 1dky | 2 | 3 | 4 | x | 6 | 1 |
| ky = 2dky | 3 | 4 | x | x | 1 | 2 |
| ky = 3dky | 4 | x | x | x | 2 | 3 |

#### Periodic connection map BC of the LEFT boundary (z=-pi\*Npol)

|  | kx = 0 | kx = 0.1 | kx = 0.2 | kx = 0.3 | kx = -0.2 | kx = -0.1 |
|--|--------|----------|----------|----------|-----------|-----------|
| ky = 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| ky = 1dky | 2 | 3 | 4 | 5 | 6 | 1 |
| ky = 2dky | 3 | 4 | 5 | 6 | 1 | 2 |
| ky = 3dky | 4 | 5 | 6 | 1 | 2 | 3 |

#### Shearless connection map BC of the LEFT/RIGHT boundary (z=+/-pi\*Npol)

|  | kx = 0 | kx = 0.1 | kx = 0.2 | kx = 0.3 | kx = -0.2 | kx = -0.1 |
|--|--------|----------|----------|----------|-----------|-----------|
| ky = 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| ky = 1dky | 1 | 2 | 3 | 4 | 5 | 6 |
| ky = 2dky | 1 | 2 | 3 | 4 | 5 | 6 |
| ky = 3dky | 1 | 2 | 3 | 4 | 5 | 6 |

#### Disconnected connection map BC of the LEFT/RIGHT boundary (<span dir="">`$$`</span> `z = \\pm \\pi \* <span dir="">N\_</span>{pol} <span dir="">$$</span>`)

|  | kx = 0 | kx = 0.1 | kx = 0.2 | kx = 0.3 | kx = -0.2 | kx = -0.1 |
|--|--------|----------|----------|----------|-----------|-----------|
| ky = 0 | x | x | x | x | x | x |
| ky = 1dky | x | x | x | x | x | x |
| ky = 2dky | x | x | x | x | x | x |
| ky = 3dky | x | x | x | x | x | x |

