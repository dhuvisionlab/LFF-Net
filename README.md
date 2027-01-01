# LFF-Net

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.2.0-red.svg)](https://pytorch.org/)
[![CUDA](https://img.shields.io/badge/CUDA-11.8-green.svg)](https://developer.nvidia.com/cuda-toolkit)

Official repository for **LFF-Net: A Lightweight Feature Fusion Network for Real-Time Small-Object Detection**.

LFF-Net is an ultra-lightweight object detector designed for real-time small-object detection in UAV and FPV-drone imagery. The framework targets challenging aerial scenes where objects are small, visually weak, and affected by high altitude, poor illumination, motion blur, cluttered backgrounds, and low foreground-background contrast.

---

## Code Availability

The complete source code, training scripts, evaluation scripts, deployment scripts, configuration files, and pretrained weights will be uploaded after the paper is accepted.

At the current stage, this repository provides the project description, dataset information, experimental summary, and planned usage instructions for reproducibility.

---

## Highlights

- **Ultra-lightweight detector** for real-time small-object detection on FPV drones.
- **FFNet backbone** for efficient multi-scale feature extraction.
- **Lightweight Feature Fusion Module (LFFM)** for low-cost feature interaction and representation enhancement.
- **BiFPN-based multi-scale fusion** for stronger bidirectional feature aggregation.
- **Depthwise separable convolution (DWConv)** for reduced computational complexity.
- Evaluated on **UAV-SOD**, **VisDrone2019**, and **DOTA-v1.5**.
- Robustness evaluated under **RGB**, **grayscale**, and **synthetic night-vision** conditions.
- Real onboard deployment on an FPV drone with **Raspberry Pi 5**, achieving approximately **20–25 FPS**.

---

## Overall Architecture

LFF-Net consists of four main components:

1. **FFNet Backbone**  
   Extracts hierarchical multi-scale features while preserving fine-grained spatial information required for small-object detection.

2. **Lightweight Feature Fusion Module (LFFM)**  
   Uses a split-refine-fuse strategy to improve feature interaction while maintaining low computational overhead.

3. **BiFPN-Based Multi-Scale Fusion**  
   Strengthens top-down and bottom-up feature aggregation for objects with large scale variation.

4. **DWConv-Based Efficient Feature Aggregation**  
   Reduces computational complexity by separating spatial filtering and channel mixing.

<p align="center">
  <img src="images/Fig.1.png" width="900" alt="LFF-Net architecture and feature fusion modules">
  <br><em>LFF-Net architecture and feature fusion modules</em>
</p>

<details>
<summary>Backbone and fusion details</summary>

<p align="center">
  <img src="images/Fig.2.jpg" width="900" alt="FFNet backbone, partial convolution and FastFusion block">
  <br><em>FFNet backbone, partial convolution and FastFusion block</em>
</p>
<p align="center">
  <img src="images/Fig.4_5.png" width="900" alt="Bidirectional feature pyramid and depthwise separable convolution">
  <br><em>Bidirectional feature pyramid and depthwise separable convolution</em>
</p>
</details>

---

## Main Results

### Benchmark Results

| Dataset | mAP<sub>50</sub> | mAP<sub>50:95</sub> | Params | FLOPs | Model Size | GPU FPS |
|---|---:|---:|---:|---:|---:|---:|
| UAV-SOD | 53.9 | 34.3 | 4.1M | 14.9G | 8.6 MB | 322 |
| VisDrone2019 | 49.3 | 33.8 | 4.1M | 14.9G | 8.6 MB | 293 |
| DOTA-v1.5 | 50.7 | 35.4 | 4.1M | 14.9G | 8.6 MB | 194 |

> **Note:** GPU FPS values were measured on the workstation GPU platform. Onboard deployment FPS was evaluated separately on the Raspberry Pi 5-based FPV drone platform.

### Qualitative Results

LFF-Net and YOLOv13s were trained and evaluated separately for each image condition. These comparisons do not measure transfer from RGB training to unseen nighttime scenes.

<details>
<summary>UAV-SOD</summary>

<p align="center">
  <img src="images/Fig.7.jpg" width="900" alt="UAV-SOD detections on RGB, grayscale and synthetic night-vision images">
  <br><em>UAV-SOD detections on RGB, grayscale and synthetic night-vision images</em>
</p>
</details>

<details>
<summary>VisDrone2019</summary>

<p align="center">
  <img src="images/Fig.8.jpg" width="900" alt="VisDrone2019 detections on RGB, grayscale and synthetic night-vision images">
  <br><em>VisDrone2019 detections on RGB, grayscale and synthetic night-vision images</em>
</p>
</details>

<details>
<summary>DOTA-v1.5</summary>

<p align="center">
  <img src="images/Fig.9.jpg" width="900" alt="DOTA-v1.5 detections on RGB, grayscale and synthetic night-vision images">
  <br><em>DOTA-v1.5 detections on RGB, grayscale and synthetic night-vision images</em>
</p>
</details>

### Onboard Deployment Result

| Platform | Camera | Inference Mode | FPS |
|---|---|---|---:|
| Raspberry Pi 5 + FPV drone | 1080p HD camera | Real-time onboard inference | 20–25 |

---

<p align="center">
  <img src="images/Fig.6.jpg" width="900" alt="FPV drone hardware and operating states">
  <br><em>FPV drone hardware and operating states</em>
</p>
<p align="center">
  <img src="images/Fig.10.jpg" width="900" alt="Onboard detections with successful examples in green and missed objects in red">
  <br><em>Onboard detections with successful examples in green and missed objects in red</em>
</p>

## Installation

> All commands and filenames below are planned examples pending the code release.

> The complete code will be released after paper acceptance. The following installation instructions are prepared for the official code release.

### 1. Clone the repository

```bash
git clone https://github.com/dhuvisionlab/LFF-Net.git
cd LFF-Net
```

### 2. Create environment

Using Conda:

```bash
conda create -n lff_net python=3.8 -y
conda activate lff_net
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Recommended environment:

```text
Ubuntu 20.04
Python >= 3.8
PyTorch 2.2.0
CUDA 11.8
OpenCV
NumPy
PyYAML
tqdm
matplotlib
```

---

## Dataset Preparation

This repository supports three datasets:

- **UAV-SOD**
- **VisDrone2019**
- **DOTA-v1.5**

Expected dataset structure:

```text
datasets/
├── UAV-SOD/
│   ├── images/
│   │   ├── train/
│   │   └── val/
│   └── labels/
│       ├── train/
│       └── val/
│
├── VisDrone2019/
│   ├── images/
│   │   ├── train/
│   │   └── val/
│   └── labels/
│       ├── train/
│       └── val/
│
└── DOTA-v1.5/
    ├── images/
    │   ├── train/
    │   └── val/
    └── labels/
        ├── train/
        └── val/
```

### Data Preprocessing

Use the dataset annotations to generate YOLO-format labels. Preserve the original train and validation splits. For custom annotations, LabelImg is optional.

Visit this link to download LabelImg:  
https://github.com/HumanSignal/labelImg

### Dataset Download

Visit this link to download the dataset:  
https://github.com/dhuvisionlab/SOD-Dataset

### DOTA-v1.5 Annotation Conversion

DOTA-v1.5 uses oriented bounding-box annotations. For LFF-Net training, the annotations should be converted into horizontal bounding boxes.

```bash
python tools/convert_dota_to_yolo.py   --src datasets/DOTA-v1.5/original_annotations   --dst datasets/DOTA-v1.5/labels
```

---

## Training

> Training scripts and configuration files will be uploaded after paper acceptance.

### Train on UAV-SOD

```bash
python tools/train.py   --config configs/train/train_uav_sod.yaml   --data configs/data/uav_sod.yaml   --model configs/model/lff_net.yaml
```

### Train on VisDrone2019

```bash
python tools/train.py   --config configs/train/train_visdrone.yaml   --data configs/data/visdrone2019.yaml   --model configs/model/lff_net.yaml
```

### Train on DOTA-v1.5

```bash
python tools/train.py   --config configs/train/train_dota.yaml   --data configs/data/dota_v15.yaml   --model configs/model/lff_net.yaml
```

---

## Evaluation

> Evaluation scripts and pretrained weights will be uploaded after paper acceptance.

### Evaluate on UAV-SOD

```bash
python tools/val.py   --weights weights/lff_net_uav_sod.pt   --data configs/data/uav_sod.yaml   --img 640
```

### Evaluate on VisDrone2019

```bash
python tools/val.py   --weights weights/lff_net_visdrone.pt   --data configs/data/visdrone2019.yaml   --img 640
```

### Evaluate on DOTA-v1.5

```bash
python tools/val.py   --weights weights/lff_net_dota.pt   --data configs/data/dota_v15.yaml   --img 640
```

---

## Robustness Evaluation

LFF-Net supports robustness evaluation under grayscale and synthetic night-vision conditions.

> Robustness preprocessing scripts will be uploaded after paper acceptance.

### Generate grayscale dataset

```bash
python tools/make_grayscale_dataset.py   --src datasets/UAV-SOD/images   --dst datasets/UAV-SOD-Grayscale/images
```

### Generate synthetic night-vision dataset

```bash
python tools/make_night_vision_dataset.py   --src datasets/UAV-SOD/images   --dst datasets/UAV-SOD-NightVision/images
```

### Evaluate an RGB checkpoint across conditions (additional experiment)

```bash
python tools/val.py   --weights weights/lff_net_uav_sod.pt   --data configs/data/uav_sod_grayscale.yaml   --img 640
```

```bash
python tools/val.py   --weights weights/lff_net_uav_sod.pt   --data configs/data/uav_sod_nightvision.yaml   --img 640
```

---

## Inference

> Inference scripts will be uploaded after paper acceptance.

### Image inference

```bash
python tools/infer_image.py   --weights weights/lff_net_uav_sod.pt   --source assets/demo.jpg   --img 640   --conf 0.25
```

### Video inference

```bash
python tools/infer_video.py   --weights weights/lff_net_uav_sod.pt   --source assets/demo.mp4   --img 640   --conf 0.25
```

---

## Model Profiling

To measure FLOPs, parameters, inference time, and FPS:

```bash
python tools/profile_model.py   --weights weights/lff_net_uav_sod.pt   --img 640   --device 0
```

---

## Raspberry Pi / FPV Drone Deployment

LFF-Net was deployed on an FPV drone platform using a Raspberry Pi 5 and a 1080p HD camera module.

> Raspberry Pi deployment scripts will be uploaded after paper acceptance.

### Install on Raspberry Pi

```bash
cd deployment/raspberry_pi
bash install_rpi.sh
```

### Run real-time camera inference

```bash
python deployment/raspberry_pi/camera_inference.py   --weights weights/lff_net_rpi.pt   --camera 0   --img 640   --conf 0.25
```

### FPS test

```bash
python deployment/raspberry_pi/fps_test.py   --weights weights/lff_net_rpi.pt   --camera 0
```

---

## Pretrained Weights

Pretrained weights will be released after manuscript acceptance.

| Model | Dataset | Download |
|---|---|---|
| LFF-Net | UAV-SOD | Coming soon |
| LFF-Net | VisDrone2019 | Coming soon |
| LFF-Net | DOTA-v1.5 | Coming soon |
| LFF-Net | Raspberry Pi deployment | Coming soon |

---

## Repository Structure

The planned repository structure is shown below. The complete code will be uploaded after the paper is accepted.

```text
LFF-Net/
├── assets/
├── configs/
│   ├── data/
│   ├── model/
│   ├── robustness/
│   └── train/
├── deployment/
│   └── raspberry_pi/
├── docs/
├── lff_net/
│   ├── data/
│   ├── engine/
│   ├── models/
│   └── utils/
├── results/
├── tools/
├── weights/
├── README.md
├── requirements.txt
├── environment.yml
├── LICENSE
└── CITATION.cff
```

---

## Citation

If this work is useful for your research, please cite our paper:

```bibtex
@misc{jobaer2026lffnet,
  title  = {{LFF-Net}: A Lightweight Feature Fusion Network for Real-Time Small-Object Detection},
  author = {Jobaer, Sayed and Muzahid, A. A. M. and Ahmed, Foysal and
            Gan, Yuan and Habib, Tushar MD Ahasan and Ahmed, Kh Shaikh and
            Shaha, Rony and Han, Hua and Sohel, Ferdous},
  year   = {2026},
  note   = {Preprint},
  url    = {https://github.com/dhuvisionlab/LFF-Net}
}
```


## Acknowledgements

This work is partly supported by the Natural Science Foundation of Shanghai, China, and the National Natural Science Foundation of China.

---

## License

The license will be updated before the official public release.

---

## Contact

For questions about the code, dataset access, or deployment, please open an issue in this repository.

Repository:

```text
https://github.com/dhuvisionlab/LFF-Net
```
