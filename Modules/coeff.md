This module contains routines to compute normalization coefficients and velocity integrals.

Public Functions
`FUNCTION ALL2L(n, k, s, m) RESULT(XOUT)`
Computes the associated-Laguerre/Laguerre to Laguerre basis transformation coefficient $`\overline{d}^{|m|}_{nkf}`$, defined as:

$`\overline{d}^{|m|}_{nkf} = \sum_{n_1 = 0}^n \sum_{k_1 =0}^k   \sum_{f_1=0}^f L_{kk_1}^{-1/2}  L_{nn_1}^{|m|-1/2}  L_{f f_1}^{-1/2} (n_1 + k_1 + f_1)!`$

Input Parameters:
- `n`: integer, degree of the first Laguerre polynomial
- `k`: integer, degree of the second Laguerre polynomials: integer, degree of the associated Laguerre polynomial
- `m`: integer, order of the associated Legendre polynomial
Output:
- `XOUT: TYPE(FM)`, the coefficient value
- 
`FUNCTION Lpjl(p, j, l) RESULT(XOUT)`
Computes the associated Laguerre series coefficient $`L_{jl}^p`$, defined as:

$`  L_{jl}^{p}  = \frac{(-1)^l (p + j + 1/2)!}{(j - l)!(l +p + 1/2 )! l!}, `$

such that:

$` L^{p+1/2}_j(x) = \sum_{l=0}^j L^p_{jl} x^l`$

Input Parameters:
- `p: real(dp)`, order of the associated Laguerre polynomial
- `j: real(dp)`, degree of the associated Laguerre polynomial
- `l: real(dp)`, degree of the coefficient
Output:
- `XOUT: TYPE(FM)`, the coefficient value

The module also contains the following internal function:

- `FUNCTION Lpjl(p, j, l) RESULT(XOUT)`
Computes the associated Laguerre series coefficient $`L_{jl}^p`$, as defined above.