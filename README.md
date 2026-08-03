# 🔬 Instance Segmentation with Mask R-CNN & YOLOv8

This repository implements instance segmentation pipelines for cell nuclei using **Mask R-CNN (ResNet50 FPN)** and **YOLOv8-seg**. It includes custom dataset loading, data augmentations using Albumentations, fine-tuning strategies, and performance evaluation (IoU & Dice Coefficient).

---

## 📌 Features

- **Mask R-CNN Fine-Tuning**: Pre-trained ResNet-50 FPN backbone with progressive unfreezing (freeze backbone for initial epochs $\to$ full fine-tuning).
- **YOLOv8-Seg**: Fast instance segmentation setup using Ultralytics YOLOv8.
- **Data Augmentation**: Robust image augmentations using `albumentations` (Flip, Random Brightness/Contrast, Rotation).
- **Evaluation Metrics**: Automated computation of **IoU (Intersection over Union)** and **Dice Coefficient**.
- **Dynamic Dataset Pathing**: Supports environment variables (`CELL_DATA_DIR`) or local fallback paths (`D:\cell_image`).

---

## 📁 Dataset Setup

The notebook uses the **Data Science Bowl 2018 / Cell Nucleus Dataset**.

### Directory Structure
Ensure your dataset is arranged in the following format:

```text
D:\cell_image\
└── stage1_train\
    ├── <image_id_1>\
    │   ├── images\
    │   │   └── <image_id_1>.png
    │   └── masks\
    │       ├── mask_1.png
    │       ├── mask_2.png
    │       └── ...
    └── <image_id_2>\
        ├── images\
        └── masks\
```

### Configurable Dataset Path
The notebook dynamically checks for the dataset path:
1. **Environment Variable**: Reads `CELL_DATA_DIR` if set.
2. **Local Fallback**: Uses `D:\cell_image` by default.

To set a custom path in terminal/PowerShell before running:
```powershell
$env:CELL_DATA_DIR="C:\path\to\your\cell_image"
```

---

## 🚀 Quick Start

### 1. Prerequisites & Installation

Install the required Python packages:

```bash
pip install torch torchvision albumentations ultralytics pillow matplotlib tqdm opencv-python
```

### 2. Running the Notebook

Open [segment.ipynb](segment.ipynb) in Jupyter Notebook, JupyterLab, or VS Code:

1. **Mask R-CNN Section**:
   - Loads `NucleusDataset` with Albumentations.
   - Runs progressive fine-tuning (20 epochs).
   - Generates and saves fine-tuned weights (`maskrcnn_finetuned.pth`).
   - Evaluates predictions using IoU and Dice scores.

2. **YOLOv8 Section**:
   - Trains `yolov8n-seg.pt` instance segmentation model.
   - Evaluates segmentation $mAP_{50}$ and $mAP_{50-95}$.
   - Saves prediction outputs under `runs/segment/`.

---

## 📊 Performance & Metrics

The notebook evaluates instance segmentation performance using:

$$\text{IoU} = \frac{\text{Area of Overlap}}{\text{Area of Union}}$$

$$\text{Dice} = \frac{2 \times \text{Area of Overlap}}{\text{Total Area}}$$
