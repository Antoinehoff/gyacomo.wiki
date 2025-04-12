You can find additional resources in this shared Google Drive:  
[Google Drive Folder](https://drive.google.com/drive/folders/1IHyEDjO3b75cFflb6VGZsiBtIlcsKNao)

#### Tutorial Slides
- Slides from the tutorial seminar are available in this folder.

#### Thesis Chapter
- **Chapter 3 of the thesis**: This chapter explains the implementation of the Gyacomo code.

#### Collision Matrices
The folder contains `collision_matrices.tar.gz`, which includes matrices for advanced collision operators:  

##### **Sugama GK Collision Operator (`gk_sugama_…`)**
- Works for **both ions and electrons**.
- Defined for:
  - Hermite and Laguerre degrees up to **P=20**, **J=10**, respectively.
  - A grid ranging from **kperp = 0 to 8** with **150 points**.
- **Note**: Be cautious with `delta t` when working at high `kperp`.

##### **Pitch Angle (Lorentz) GK Collision Operator (`gk_pitchangle_…`)**
- Works for **species-like only** (not both ions and electrons).
- Defined for:
  - Hermite and Laguerre degrees up to **P=20**, **J=10**, respectively.
  - A grid ranging from **kperp = 0 to 8** with **150 points**.
- **Note**: Be cautious with `delta t` when working at high `kperp`.

##### **Landau GK Collision Operator (`gk_landau_…`)**
- Works for **both ions and electrons**.
- Defined for:
  - Hermite and Laguerre degrees up to **P=10**, **J=5**, respectively.
  - A grid ranging from **kperp = 0 to ~1** with **20 points**.
- **Important Notes**:  
  - The matrices are stored up to **kperp = 2** with **20 additional points**, but it is strongly recommended to set `collision_kcut = 1` when using this operator for stability.  
  - Using higher `kperp` values may not converge and could introduce strongly negative eigenvalues, reducing `delta t`.

#### Libraries
- A `libraries` folder contains the required compressed libraries to compile and run Gyacomo on a Linux platform:
  - **HDF5**  
  - **futils**  
  - **FM libraries**

#### Gallery
- A `gallery` folder is included with movies and illustrations showcasing what has been achieved with Gyacomo.
