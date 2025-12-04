# MinkowskiEngine Prebuilt Wheels (CUDA + PyTorch Matched)

This repository provides **precompiled MinkowskiEngine wheels** for Linux (x86_64),
built with CUDA support and matched precisely to specific **PyTorch** and **Python** versions.
The wheels are built from the official NVIDIA MinkowskiEngine source:

🔗 https://github.com/NVIDIA/MinkowskiEngine

These wheels are used in high-performance 3D deep-learning pipelines (CLIMB-3D, Dyno3D,
FSCIL segmentation, etc.) and allow reproducible installation without rebuilding CUDA kernels.

---

# 🔰 Release Notes

Every GitHub Release contains:

- ✔ MinkowskiEngine version  
- ✔ PyTorch version used for compilation  
- ✔ CUDA runtime (`torch.version.cuda`)  
- ✔ Python version  
- ✔ nvcc version  
- ✔ Base CUDA image  
- ✔ Precompiled `.whl` file  

Wheels are named with **full environment metadata**:

```
minkowskiengine-<ME_VER>-torch<TORCH_VER>-cu<CUDA>-py<PY>-linux_x86_64.whl
```

Example:

```
minkowskiengine-0.5.4-torch2.7.0-cu118-py310-linux_x86_64.whl
```

Pip installs renamed wheels absolutely fine.

---

# 📌 How to Choose the Correct Wheel

Match these three:

1. **Python version**  
2. **Torch version**  
3. **CUDA runtime** (`torch.version.cuda`)

Example environment:

```
Python             = 3.10
torch.__version__  = 2.7.0+cu118
torch.version.cuda = 11.8
```

Choose a wheel ending in:

```
torch2.7.0-cu118-py310
```

---

# 📊 Compatibility Table

| Wheel Filename                                               | Python | Torch        | CUDA | Base Image                                   |
|--------------------------------------------------------------|--------|--------------|------|-----------------------------------------------|
| minkowskiengine-0.5.4-torch2.7.0-cu118-py310-linux_x86_64.whl | 3.10   | 2.7.0+cu118  | 11.8 | nvidia/cuda:11.8.0-devel-ubuntu22.04          |

(Add more after building more wheels.)

---

# 📦 Installation

```bash
pip install --no-deps minkowskiengine-*.whl
```

or download from GitHub Releases:

```bash
wget https://github.com/vgthengane/minkowski-wheels/releases/download/<TAG>/minkowskiengine-*.whl
pip install --no-deps minkowskiengine-*.whl
```

Apptainer `%post` example:

```bash
ME_URL="https://github.com/vgthengane/minkowski-wheels/releases/download/<TAG>/minkowskiengine-*.whl"
TMP="/tmp/minkowski.whl"

curl -L "$ME_URL" -o "$TMP"
pip install --no-deps "$TMP"
rm -f "$TMP"
```

---

# 🛠 Build a New Wheel (Use This Exact Script)

Run inside Apptainer sandbox or any CUDA-enabled Linux system.

```bash
# -----------------------------
# System dependencies
# -----------------------------
apt-get update
apt-get install -y git build-essential cmake ninja-build libopenblas-dev
apt-get clean
rm -rf /var/lib/apt/lists/*

# -----------------------------
# Clone official MinkowskiEngine
# -----------------------------
cd /tmp
git clone --recursive https://github.com/NVIDIA/MinkowskiEngine.git
cd MinkowskiEngine

# -----------------------------
# CUDA/NVCC configs
# -----------------------------
export TORCH_CUDA_ARCH_LIST="6.0 6.1 6.2 7.0 7.2 7.5 8.0 8.6"
export TORCH_NVCC_FLAGS="-Xfatbin -compress-all"

unset CC CXX CUDAHOSTCXX
export CC=/usr/bin/gcc
export CXX=/usr/bin/g++
export MAX_JOBS=4

# -----------------------------
# Build wheel
# -----------------------------
python setup.py bdist_wheel --force_cuda --blas=openblas

# -----------------------------
# Rename wheel with metadata
# -----------------------------
ME_VER=$(python - <<'EOF'
import MinkowskiEngine as ME
print(ME.__version__)
EOF
)

TORCH_VER=$(python - <<'EOF'
import torch
print(torch.__version__.replace("+",""))
EOF
)

CUDA_VER=$(python - <<'EOF'
import torch
print(torch.version.cuda.replace(".",""))
EOF
)

PY_VER=$(python - <<'EOF'
import sys
print(f"{sys.version_info.major}{sys.version_info.minor}")
EOF
)

ORIG_WHL=$(ls dist/*.whl)
NEW_WHL="minkowskiengine-${ME_VER}-torch${TORCH_VER}-cu${CUDA_VER}-py${PY_VER}-linux_x86_64.whl"

mv "$ORIG_WHL" "dist/${NEW_WHL}"

echo "Wheel created:"
echo "  dist/${NEW_WHL}"
```

Final wheel path:

```
/tmp/MinkowskiEngine/dist/minkowskiengine-<VER>-torch<VER>-cu<VER>-py<VER>-linux_x86_64.whl
```

Upload this into GitHub Releases.

---

# 🧪 Verify After Install

```python
import torch, MinkowskiEngine as ME
print("Torch:", torch.__version__)
print("CUDA runtime:", torch.version.cuda)
print("ME version:", ME.__version__)
print("Location:", ME.__file__)
```

---

# 🔗 Repositories

- Official ME (NVIDIA): https://github.com/NVIDIA/MinkowskiEngine  
- This wheels repo: https://github.com/vgthengane/minkowski-wheels  
- CLIMB-3D research repo: https://github.com/vgthengane/CLIMB-3D  

---

# 📄 License

Upstream MinkowskiEngine — Apache 2.0  
This repository distributes **precompiled binaries only** for reproducibility.

---
