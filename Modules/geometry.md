<div>

<div>

</div>
</div>
<div>

<div>

<div>

<div>

#### Overview

The `geometry` module provides functionality for computing geometrical quantities and is adapted from B.J.Frei's MOLIX code (2021). The module uses several other Sources such as `prec_const`, `model`, `grid`, `array`, `fields`, `basic`, `calculus`, and `miller`.

</div>
</div>
</div>
</div>#### Variables

The `geometry` module has the following public, protected variables:

* `geom`: a character variable for the type of geometrical configuration.
* `q0`: a real variable for the safety factor.
* `shear`: a real variable for the magnetic field shear.
* `eps`: a real variable for the inverse aspect ratio.
* `alpha_MHD`: a real variable for the Shafranov shift effect alpha = -q2 R dbeta/dr.
* `kappa`: a real variable for the elongation (1 for circular).
* `s_kappa`: a real variable for the r normalized derivative `skappa = r/kappa dkappa/dr`.
* `delta`: a real variable for the triangularity.
* `s_delta`: a real variable for the `sdelta = r/sqrt(1-delta2) ddelta/dr`.
* `zeta`: a real variable for the squareness.
* `s_zeta`: a real variable for the `szeta = r dzeta/dr`.
* `shift_y`: a real variable for the shift in the parallel z-BC if shearless.
* `parallel_bc`: a character variable to choose the type of parallel BC for the unconnected kx modes.
* `edge_opt`: a real variable meant to redistribute the points in z (unused in `geometry`).
* `major_R`: a real variable for the major radius.
* `major_Z`: a real variable for the vertical elevation.
* `dpdx_pm_geom`: a real variable for the amplitude of the magnetic equilibrium pressure gradient.
* `C_y`: a real variable to define the y coordinate as `Cy (q theta - phi)`.
* `C_xy`: a real variable to define the x coordinate as `B = Cxy Vx x Vy`.
* `SHEARED`: a logical variable to indicate whether the magnetic geometry has shear or not.
* `Ckxky`: a real array of dimensions `kx, ky, z, odd/even p` for the curvature.
* `Jacobian`: a real array of dimensions `z, odd/even p` for the Jacobian.
* `iInt_Jacobian`: a complex variable for the inverse integrated Jacobian.
* `gxx, gxy, gxz, gyy, gyz, gzz`: real arrays of dimensions `z, odd/even p` for the metric tensor.
* `dxdr, dxdZ, Rc, phic, Zc`: real arrays of dimensions `z, odd/even p` for the derivatives of the magnetic field strength.