# 🚀 Sign2Motion-Neural-Text-to-Sign-Animation-System

## [[Paper]](https://openaccess.thecvf.com/content/CVPR2022/papers/Guo_Generating_Diverse_and_Natural_3D_Human_Motions_From_Text_CVPR_2022_paper.pdf)

![teaser_image](https://github.com/EricGuo5513/text-to-motion/blob/main/docs/teaser_image.png)

This project implements a deep learning pipeline for generating **3D human motion from natural language descriptions**. It is based on the CVPR 2022 work:

**"Generating Diverse and Natural 3D Human Motions from Text"**

---

## 📌 Overview

Given a text description like:

> *"A person rises from the ground, walks in a circle, and lies back down."*

The model generates a sequence of **3D human poses (motion)** that follows the input text.

---

## 🧠 Key Features

* 🔹 Text → Motion generation using deep learning
* 🔹 Sequence-to-sequence architecture (GRU-based)
* 🔹 Motion representation using 3D joint vectors
* 🔹 Training and inference pipelines
* 🔹 Support for HumanML3D dataset
* 🔹 Extendable to sign language motion generation

---

## 🏗️ Project Structure

```id="f3zj2u"
text-to-motion-main/
│
├── common/                # Skeleton, quaternion utilities
├── data/                  # Dataset loaders
├── motion_loaders/        # Motion preprocessing
├── networks/              # Model architectures
├── options/               # Config files
├── scripts/               # Motion processing scripts
├── utils/                 # Helper functions
│
├── train_comp_v6.py       # Main training script
├── train_decomp_v3.py     # Motion autoencoder
├── train_length_est.py    # Length predictor
├── gen_motion_script.py   # Generate motion
├── requirements.txt
└── input.txt
```

---

## ⚙️ Setup Instructions

### 1. Create Environment

```bash id="o8np9w"
conda create -n t2m python=3.8
conda activate t2m
```

---

### 2. Install Dependencies

```bash id="4v1mbg"
pip install -r requirements.txt
```

> ⚠️ Note: You may need to fix some dependencies manually (NumPy, spaCy).

---

### 3. Fix Compatibility Issue (IMPORTANT)

Edit:

```id="mf57aa"
common/quaternion.py
```

Replace:

```python id="mzkz0z"
np.float
```

with:

```python id="t3n4v4"
float
```

---

## 📂 Dataset Setup

Create dataset directory:

```bash id="69fsvt"
mkdir dataset
```

Place dataset like:

```id="2a7ksd"
dataset/
└── HumanML3D/
    ├── new_joint_vecs/
    ├── texts/
    ├── train.txt
    ├── val.txt
    ├── test.txt
    ├── Mean.npy
    └── Std.npy
```

---

## 📦 Checkpoints Setup

```bash id="g7j7ur"
mkdir checkpoints
mkdir checkpoints/t2m
```

Download pretrained models and place them in:
https://drive.google.com/file/d/1IgrFCnxeg4olBtURUHimzS03ZI0df_6W/view

```id="17w0m5"
checkpoints/t2m/
```

---

## ▶️ Training

### Train Text-to-Motion Model

```bash id="9njr02"
python train_comp_v6.py --name test --gpu_id -1
```

---

## 🎯 Generate Motion

Edit `input.txt`:

```id="xyqf2o"
a person is walking forward
a person is running
a person is waving
```

Run:

```bash id="s4q3i4"
python gen_motion_script.py --name test --text_file input.txt --gpu_id -1
```

---

## 🧪 Example Inputs

* "a person is walking forward"
* "a person is jumping"
* "a person is waving their hand"

---

## 📊 Evaluation

```bash id="b2d4rk"
python final_evaluations.py
```

---

## ⚠️ Limitations

* Not trained specifically for sign language
* Requires dataset setup for full performance
* Training is resource-intensive

---

## 🚀 Future Work

* 🔹 Integrate Motion-S (sign language dataset)
* 🔹 Use Transformer-based models
* 🔹 Improve motion realism
* 🔹 Add real-time visualization

---

## 📜 Acknowledgements

* Based on CVPR 2022 Text-to-Motion research

---

## 👨‍💻 Author

**Jitesh Maurya**
Computer Science Student | Deep Learning Enthusiast

---
