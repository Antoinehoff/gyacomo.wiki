The module `closure` aims to store moment hierarchy closure models. It does not contains variables and has a single public routine that is called in order to apply the closure on the ghost cells of the `moments_a` array for `$p>P$` and `$j>J$`.

The choice of closure model is stored in the variables `CLOS` in the `model` module. The implemented closure models are 
- `CLOS`=0 for zero truncation of all moments s.t. `$p>P$` or `$j>J$`.
- `CLOS`=1 for a maximal degree truncation where all moments of degree `$p+2j>d$` are truncated. `$d$` is the maximal degree where all moments are represented given a set `$(P,J)$`. _We do not report significant improvement of the results obtained with this closure than the simple zero truncation one._
- 