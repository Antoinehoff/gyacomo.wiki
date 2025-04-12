# Welcome to the Gyacomo Code Wiki

This is the official wiki for **Gyacomo** (Gyrokinetic Advanced Collision Moment solver). While the wiki is in its early stages, it already provides a comprehensive guide to help you with the installation and setup of Gyacomo.

---

## General Information

- The **source code** is located in the `src` directory.  
- The `local` directory contains two key files:  
  - `dirs.inc`  
  - `make.inc`  
  These files provide contextual information (e.g., directories, library locations) required for the `Makefile` to function correctly.  
- The `matlab` directory serves as a personal archive for post-processing scripts. This directory is not the focus of this wiki, and **MATLAB is not required** to use Gyacomo.  
- Code outputs are generated in **HDF5 format**, which can be easily processed using Python scripts.  

For additional resources, you can access the slides from a tutorial session here:  
[Google Drive Tutorial Slides](https://drive.google.com/drive/folders/1IHyEDjO3b75cFflb6VGZsiBtIlcsKNao)

---

## Citing Gyacomo

If you use Gyacomo in your research, **please cite the following paper**:

- **Hoffmann, A.C.D., Frei, B.J., & Ricci, P. (2023)**  
  *Gyrokinetic moment-based simulations of the Dimits shift.*  
  Journal of Plasma Physics, 89(6), 905890611.  
  [doi:10.1017/S0022377823001320](https://doi.org/10.1017/S0022377823001320)

### Additional References

For results and applications involving **kinetic electrons in a simplified geometry**, please refer to:  

- **Hoffmann, A.C.D., Frei, B.J., & Ricci, P. (2023)**  
  *Gyrokinetic simulations of plasma turbulence in a Z-pinch using a moment-based approach and advanced collision operators.*  
  Journal of Plasma Physics, 89(2), 905890214.  
  [doi:10.1017/S0022377823000284](https://doi.org/10.1017/S0022377823000284)

For details on the **linear analysis of the GM approach**, see:  

- **Frei, B.J., Hoffmann, A.C.D., Ricci, P., Brunner, S., & Tecchioll, Z. (2023)**  
  *Moment-based approach to the flux-tube linear gyrokinetic model.*  
  Journal of Plasma Physics, 89(4), 905890414.  
  [doi:10.1017/S0022377823000715](https://www.cambridge.org/core/journals/journal-of-plasma-physics/article/momentbased-approach-to-the-fluxtube-linear-gyrokinetic-model/573D59264DE491C3EC7614BB69B3A475)