The module `closure` aims to store moment hierarchy closure models. It does not contains variables and has a single public routine that is called in order to apply the closure on the ghost cells of the `moments_a` array for $`p>P`$ and $`j>J`$.

The choice of closure model is stored in the variables `CLOS` in the `model` module. The implemented closure models are 
- `CLOS`=0 for zero truncation of all moments s.t. `$p>P$` or `$j>J$`.
- `CLOS`=1 for a maximal degree truncation where all moments of degree $`p+2j>d`$ are truncated, where $`d=\min(P,2*J+1)`$ is the maximal degree where all moments are represented given a set $`(P,J)`$. e.g. $`d = 3`$ means that only the moments s.t. $`p+2j \leq 3`$ are evolved, i.e. $`(p,j) = (0,0),(1,0),(0,1),(2,0),(1,1),(3,0)`$.
_We do not report significant improvement of the results obtained with this closure than the simple zero truncation one._

The routine `ghosts_lower_truncation` set to 0 all negative degree moments which is analytically correct. (We use ghosts there to avoid `if` statements in the RHS computation.)

The routine `ghosts_upper_truncation` set to 0 all moments s.t. `$p>P$` or `$j>J$`.