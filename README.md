# Spatial and Transformed Domain Residual Networks for Single-Image Super-Resolution

Official PyTorch implementation of **"Spatial and Transformed Domain Residual Networks for Single-Image Super-Resolution"**.

The model learns residual features in both the **spatial domain** and a **transformed domain**, then combines them to reconstruct a high-resolution (HR) image from a single low-resolution (LR) input.

---

## Project Structure

```
Spatial-Transformed-Residual-SISR/
├── data/
│   ├── train/
│   │   ├── HR/                 # High-resolution training images
│   │   └── LR/                 # Low-resolution training images (x2, x3, x4)
│   ├── val/
│   │   ├── HR/
│   │   └── LR/
│   └── test/                   # Benchmark sets (Set5, Set14, BSD100, Urban100, ...)
├── notebooks/
│   └── main.ipynb              # End-to-end training and evaluation notebook
# Saved model weights (.pth)
├── results/                    # Super-resolved outputs and figures
├── requirements.txt
├── LICENSE
└── README.md
```

> **Note:** Change the tree above to match your repository if your file names are different.

---

## Requirements

| Component      | Tested version                          |
|----------------|------------------------------------------|
| OS             | Windows 10/11 (Linux should also work)   |
| Python         | 3.10 or newer                            |
| PyTorch        | 2.7 or newer (with CUDA support)         |
| CUDA           | 12.8 or newer                            |
| GPU            | NVIDIA GeForce RTX 5070 Ti (16 GB)       |

Python packages:

```
torch
torchvision
numpy
opencv-python
matplotlib
tqdm
scikit-image
jupyter
ipywidgets
```

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/Spatial-Transformed-Residual-SISR.git
cd Spatial-Transformed-Residual-SISR
```

### 2. Create a conda environment

```bash
conda create -n sisr python=3.10 -y
conda activate sisr
```

## Datasets

The model is trained on a standard super-resolution training set and evaluated on common benchmark sets:

| Purpose    | Dataset                                   |
|------------|-------------------------------------------|
| Training   | DIV2K (800 training images)               |
| Validation | DIV2K (100 validation images)             |
| Testing    | Set5, Set14, BSD100, Urban100             |

Download the datasets and put them under `data/` as shown in [Project Structure](#project-structure). LR images are made from HR images by bicubic downsampling with scale factors ×2, ×3 and ×4.

> Change this section if you use other datasets or a different degradation model.


## Citation

If you find this work useful, please cite:

```bibtex
@article{ahmad2026spatial,
  title   = {Spatial and Transformed Domain Residual Networks for Single-Image Super-Resolution},
  author  = {Ahmad, Faizan and Iqbal, Naveed and Brahmi, Brahim},
  journal = {<Journal Name>},
  year    = {2026}
}
```

---

## Acknowledgments

This work was supported by the Interdisciplinary Research Center for Communication Systems and Sensing and the Department of Electrical Engineering, King Fahd University of Petroleum and Minerals (KFUPM), Dhahran, Saudi Arabia.

---

## Contact

For questions or issues, please open a GitHub issue or contact:

- **Naveed Iqbal**: naveediqbal@kfupm.edu.sa
