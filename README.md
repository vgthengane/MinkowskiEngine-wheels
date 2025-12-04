# MinkowskiEngine Prebuilt Wheels

This repository hosts **precompiled MinkowskiEngine wheels** with full **CUDA** and **OpenBLAS** support.  
The wheels are built inside controlled Apptainer/HPC environments to ensure **reproducible**, **portable**, and **fast** installation across advanced 3D deep learning projects.

## 🔗 Upstream Source (Official NVIDIA Repository)

These wheels are built directly from the official NVIDIA MinkowskiEngine project:

➡️ **https://github.com/NVIDIA/MinkowskiEngine**

Refer to the upstream repository for source code, documentation, and development notes.

## 📌 Main Project Using These Wheels

These wheels are primarily used for 3D semantic segmentation, FSCIL, Dyno3D, and CLIMB-3D research pipelines:

➡️ **https://github.com/vgthengane/CLIMB-3D**

## 🎯 Purpose

Compiling MinkowskiEngine can be challenging in modern HPC/Apptainer setups due to:

- NVCC incompatibilities (`-fopenmp` errors)
- CUDA ↔ PyTorch ABI mismatches  
- Missing BLAS / inconsistent compilers  
- Multi-architecture GPU build complexities  

Prebuilt wheels solve this by providing:

- **One-time build**  
- **Reusable binary**  
- **Fast installation**  
- **Stable reproducibility across images**

No more compiler debugging or long build times.

## 📦 Installation

Download and install directly:

```bash
wget https://github.com/vgthengane/minkowski-wheels/releases/download/v0.1/MinkowskiEngine.whl \
     -O MinkowskiEngine.whl

pip install --no-deps MinkowskiEngine.whl
```
