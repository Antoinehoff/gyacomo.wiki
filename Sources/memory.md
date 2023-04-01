This routine allocate the memory required by the variables in the [fields module](Sources/fields) and [array module](Sources/array).

## List of arrays and dimensions

#### Arrays with ghost cells

| Name | Species | Hermite | Laguerre | ky | kx | z | time lvl | SG |
|------|---------|---------|----------|----|----|---|----------|----|
| `moments` | <span dir="">✓</span> | <span dir="">✓</span>+ghosts | <span dir="">✓</span>+ghosts | <span dir="">✓</span> | <span dir="">✓</span> | <span dir="">✓</span>+ghosts | <span dir="">✓</span> |  |
| `nadiab_moments` | ✓ | ✓+ghosts | ✓+ghosts | ✓ | ✓ | ✓+ghosts |  |  |
| `ddz_napj` | ✓ | ✓+ghosts | ✓+ghosts | ✓ | ✓ | ✓ |  |  |
| `ddzND_napj` | ✓ | ✓+ghosts | ✓+ghosts | ✓ | ✓ | ✓ |  |  |
| `kernel` | ✓ |  | ✓+ghosts | ✓ | ✓ | ✓ |  | ✓ |
| `phi` |  |  |  | ✓ | ✓ | ✓+ghosts |  |  |
| `psi` |  |  |  | ✓ | ✓ | ✓+ghosts |  |  |

#### Arrays without ghost cells

| Name | Species | Hermite | Laguerre | ky | kx | z | time lvl |
|------|---------|---------|----------|----|----|---|----------|
| `moments_rhs` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `Capj` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| `Sapj` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| `napjz` | ✓ | ✓ | ✓ |  |  | ✓ |  |
| `dens` | ✓ |  |  | ✓ | ✓ | ✓ |  |
| `upar` | ✓ |  |  | ✓ | ✓ | ✓ |  |
| `uper` | ✓ |  |  | ✓ | ✓ | ✓ |  |
| `Tpar` | ✓ |  |  | ✓ | ✓ | ✓ |  |
| `Tper` | ✓ |  |  | ✓ | ✓ | ✓ |  |
| `temp` | ✓ |  |  | ✓ | ✓ | ✓ |  |
| `inv_poisson_op` |  |  |  | ✓ | ✓ | ✓ |  |
| `inv_ampere_op` |  |  |  | ✓ | ✓ | ✓ |  |
| `inv_pol_ion` |  |  |  | ✓ | ✓ | ✓ |  |
| `xnapj` | ✓ | ✓ | ✓ |  |  |  |  |
| `xnapp2j` | ✓ | ✓ |  |  |  |  |  |
| `xnapp1j` | ✓ | ✓ |  |  |  |  |  |
| `xnapm1j` | ✓ | ✓ |  |  |  |  |  |
| `xnapm2j` | ✓ | ✓ |  |  |  |  |  |
| `xnapjp1` | ✓ |  | ✓ |  |  |  |  |
| `xnapjm1` | ✓ |  | ✓ |  |  |  |  |
| `ynapp1j` | ✓ | ✓ | ✓ |  |  |  |  |
| `ynapm1j` | ✓ | ✓ | ✓ |  |  |  |  |
| `ynapp1jm1` | ✓ | ✓ | ✓ |  |  |  |  |
| `ynapm1jm1` | ✓ | ✓ | ✓ |  |  |  |  |
| `znapm1j` | ✓ | ✓ | ✓ |  |  |  |  |
| `znapm1jp1` | ✓ | ✓ | ✓ |  |  |  |  |
| `znapm1jm1` | ✓ | ✓ | ✓ |  |  |  |  |
| `xphij` | ✓ | ✓ | ✓ |  |  |  |  |
| `xphijp1` | ✓ | ✓ | ✓ |  |  |  |  |
| `xphijm1` | ✓ | ✓ | ✓ |  |  |  |  |
| `xpsij` | ✓ | ✓ | ✓ |  |  |  |  |
| `xpsijp1` | ✓ | ✓ | ✓ |  |  |  |  |
| `xpsijm1` | ✓ |  | ✓ | ✓ |  |  |  |
| `dnjs` |  |  | ✓✓✓ |  |  |  |  |
| `dv4_Hp_coeff` |  | ✓✓ |  |  |  |  |  |
| `Cab_F` | ✓✓ | ✓✓ | ✓✓ | ✓ | ✓ | ✓ |  |
| `Cab_T` | ✓✓ | ✓✓ | ✓✓ | ✓ | ✓ | ✓ |  |
| `Caa` | ✓ | ✓✓ | ✓✓ | ✓ | ✓ | ✓ |  |
| `nuCself` | ✓ | ✓✓ | ✓✓ | ✓ | ✓ | ✓ |  |

