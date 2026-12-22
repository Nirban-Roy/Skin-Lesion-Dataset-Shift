<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b2447,50:19376d,100:576cbc&height=180&section=header&text=Skin%20Lesion%20Dataset%20Shift&fontColor=ffffff&fontSize=40&fontAlignY=35&desc=Hybrid%20hyperbolic%20network%20for%20skin%20lesion%20classification&descAlignY=58" alt="Skin Lesion Dataset Shift" />

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![Kaggle](https://img.shields.io/badge/Kaggle-FFCB2F?style=for-the-badge&logo=kaggle&logoColor=white)

**[Live website](https://nirban-roy.github.io/Skin-Lesion-Dataset-Shift/)**

</div>

A small skin lesion classifier, trained on dermoscopy images of one clinic and tested on images from another hospital and on smartphone photographs, and compared with ten other networks under one fixed setup.

## Features

| | |
|---|---|
| **Seven classes** | Actinic keratosis, basal cell carcinoma, benign keratosis, dermatofibroma, melanoma, nevus and vascular lesions |
| **Hybrid network** | 6.8 million parameters, MBConv stages followed by hybrid blocks |
| **Hyperbolic scores** | Class scores are distances to hyperplanes in the Poincaré ball |
| **Fair comparison** | Against 10 known networks, all written by us, trained from random weights with identical data, loss and schedule |
| **Shifted test sets** | BCN20000 (another hospital) and PAD-UFES-20 (smartphone photographs) |
| **Statistics** | Paired bootstrap intervals by lesion, results by class and by skin tone |

## How it works

```mermaid
flowchart LR
    L[("HAM10000<br/>training images")]:::store -.-> B
    A(["Skin image<br/>160 x 160"]):::input --> B["Stem and MBConv<br/>stages"]:::process
    B --> C["Hybrid blocks<br/>384 channels"]:::process
    C --> D[/"Feature in the<br/>Poincaré ball"/]:::data
    D --> E["Hyperplane<br/>scores"]:::process
    E --> F{"Highest<br/>class score"}:::decision
    F --> G(["One of seven<br/>lesion classes"]):::output
    classDef input fill:#0b2447,stroke:#04112a,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef process fill:#19376d,stroke:#0b2447,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef data fill:#576cbc,stroke:#19376d,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef decision fill:#d9730d,stroke:#7c3f04,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef store fill:#6b4c9a,stroke:#3a2760,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef output fill:#c53030,stroke:#63171b,color:#FFFFFF,stroke-width:2px,font-weight:bold
```

## Run it

You need a web browser and a free [Kaggle](https://www.kaggle.com) account, which gives you a GPU.

**[Download the code as ZIP](https://github.com/Nirban-Roy/Skin-Lesion-Dataset-Shift/archive/refs/heads/main.zip)**

### Main model

<img src="figures/run-main-model.svg" alt="1. Get the code: press Code and then Download ZIP, and unzip it. 2. Log in to kaggle.com, press Create and then New Notebook. 3. File, Import Notebook, main-model/Proposed-Network/Proposed-Network.ipynb. 4. Add Input and add these three datasets: kmader/skin-cancer-mnist-ham10000, andrewmvd/isic-2019, mahdavi1202/skin-cancer. 5. Session options: GPU T4 x2. 6. Save Version, Save and Run All (Commit), Save. 7. From the Output tab, download results.json." width="640">

### Comparison models

<img src="figures/run-comparison.svg" alt="1. New Notebook, Import Notebook, one notebook from comparison/, for example comparison/ResNet-18/ResNet-18.ipynb. 2. Add the same three datasets and settings, then Save and Run All (Commit)." width="640">

The trained weights are not stored here because of their size. Your own run creates them. Results of a new run can differ slightly. All scores in this repository are single runs with seed 42. This is research code and not a medical device.

## Directory structure

```text
Skin-Lesion-Dataset-Shift/
├── comparison/
│   ├── ConvNeXt-T/
│   ├── DenseNet-121/
│   ├── EfficientNet-B0/
│   ├── MedMamba-lite/
│   ├── MobileNetV3/
│   ├── ResNet-18/
│   ├── ResNet-50/
│   ├── Swin-T/
│   ├── Vim-lite/
│   └── ViT-S/
├── figures/
├── main-model/
│   ├── Proposed-Network/
│   │   ├── Proposed-Network.ipynb
│   │   └── Proposed-Network-results.json
│   └── ablation/
├── index.html
└── README.md
```

Each model folder holds its notebook and its results file. The folder `main-model/ablation` holds the results of the seven ablation variants.

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
