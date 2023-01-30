GYACOMO contains several options to initialize the system:

- Each (kx, ky, z) point is excited with a random noise of amplitude `init_noiselvl` and background `init_background`. By changing the parameter `INIT_OPT,` this can be done for the electrostatic potential (`INIT_OPT='phi'`), for the gyrodensity (`INIT_OPT='mom00'`), or for all the moments (`INIT_OPT='allmom'`).
- Power of the Jacobian initialization as in GENE with `INIT_OPT='ppj'`. (WIP)

_Remarks:_

- We observed with A. Volcokas that the initialization "mom00" may create numerical instability when using kinetic electrons. This can be due to high-frequency parallel electron response and it is recommended to use the "phi" initialization instead.