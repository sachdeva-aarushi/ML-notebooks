# AgriAgent

**A Deep Learning-powered Agricultural Intelligence Agent for Crop Disease Identification.**

AgriAgent is a computer vision project that uses Convolutional Neural Networks (CNNs) to identify potential crop diseases from leaf images. It aims to combine image classification, confidence assessment and intelligent decision-making to provide preliminary crop health insights.

## Overview

Crop diseases can significantly affect agricultural productivity. Early identification of visible symptoms can help farmers and agricultural professionals decide when further inspection or intervention is needed.

AgriAgent explores how Deep Learning can support this process by analysing leaf images and identifying visual patterns associated with different crop health conditions.

The project uses PyTorch to develop and train a CNN-based image classification model using the PlantVillage dataset.

## Objectives

- Identify crop diseases from leaf images.
- Distinguish between healthy and diseased crop leaves.
- Explore CNN-based image feature extraction and classification.
- Evaluate model performance across multiple disease categories.
- Incorporate confidence-based assessment and decision-making.
- Develop a lightweight agricultural intelligence agent.

## Dataset

**PlantVillage Dataset**

The project uses the PlantVillage dataset, which contains images of healthy and diseased leaves across multiple crop varieties.

Dataset: [PlantVillage – Kaggle](https://www.kaggle.com/datasets/emmarex/plantdisease)

The dataset is organised into crop-specific disease categories, with each category containing corresponding leaf images.

The dataset is not included in this repository.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| PyTorch | Deep Learning and CNN development |
| Torchvision | Image processing and dataset loading |
| NumPy | Numerical computations |
| Pandas | Dataset analysis |
| Pillow | Image processing |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Scikit-learn | Model evaluation |

## Project Structure

```text
agriagent/
│
├── agriagent.ipynb
├── README.md
│
└── dataset/
    └── PlantVillage/
        ├── Pepper__bell___Bacterial_spot/
        ├── Pepper__bell___healthy/
        ├── Potato___Early_blight/
        ├── Potato___Late_blight/
        ├── Potato___healthy/
        └── Tomato___...