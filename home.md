This is the home page of the GYACOMO code wiki. This wiki is at its earliest stage but is already able to lead you through the complete installation of GYACOMO.

#### General informations

The source code is located in the `src` directory. The `local` directory contains `dirs.inc` and `make.inc` that contains contextual information (directories, location of libraries etc.) for the `Makefile` to work. The `matlab` directory serves as a personal archive and storage for post-processing scripts and is not the object of this wiki. It is not necessary to have Matlab installed to use GYACOMO. The output of the code is in HDF5 format and can be read with Python scripts as well.

You can find the slides of a tutorial session in this [Google Drive](https://drive.google.com/drive/folders/1IHyEDjO3b75cFflb6VGZsiBtIlcsKNao).

#### Table of content

- [Installation tutorial](Tutorial) of the required library and of the code compilation
- [Input parameters](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Input-parameters)
- [Initialization options](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Initialization).
- [list of the sources](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Sources) and documentation pages per module (work in progress).
- [Parallel boundary conditions](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Parallel-boundary-conditions) for sheared flux tube.
- [Possible improvements](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/List-of-possible-improvements).
- [Numerical experiments and illustrations](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Numerical-experiments-and-illustrations).
- [Acknowledgements](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Acknowledgements).

##### Citing GYACOMO

If you use GYACOMO in your work, **please** **cite at least the following paper**:

- Hoffmann, A.C.D., Frei, B.J. & Ricci, P. (2023). Gyrokinetic moment-based simulations of the Dimits shift. Journal of Plasma Physics, 89(6), 905890611. [doi:10.1017/S0022377823001320](https://doi.org/10.1017/S0022377823001320)

You can also find results and application with kinetic electrons in a simplified geometry here

- Hoffmann, A.C.D., Frei, B.J. & Ricci, P. (2023). Gyrokinetic simulations of plasma turbulence in a Z-pinch using a moment-based approach and advanced collision operators. Journal of Plasma Physics, 89(2), 905890214. [doi:10.1017/S0022377823000284](https://doi.org/10.1017/S0022377823000284)

For the linear analysis of the GM approach see

- Frei, B.J., Hoffmann, A.C.D., Ricci, P., Brunner, S., & Tecchioll, Z. (2023). Moment-based approach to the flux-tube linear gyrokinetic model. Journal of Plasma Physics, 89(4), 905890414. [doi:10.1017/S0022377823000715](https://www.cambridge.org/core/journals/journal-of-plasma-physics/article/momentbased-approach-to-the-fluxtube-linear-gyrokinetic-model/573D59264DE491C3EC7614BB69B3A475)