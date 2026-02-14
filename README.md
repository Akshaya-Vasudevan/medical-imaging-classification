# Medical Imaging Classification

This project fine-tunes a pretrained Vision Transformer (ViT-Base Patch16-224) model to classify chest X-ray images into:

- Normal
- Pneumonia

---

## Dataset

Dataset: Chest X-Ray Pneumonia  
Source: <https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia>

The dataset is not included in this repository.

### Setup

1. Download the dataset from Kaggle.
2. Extract it.
3. Place it inside the project as:

```
data/chest_xray/
├── train/
├── val/
└── test/
```


---

## Installation

Install dependencies:

pip install -r requirements.txt

---

## How to Run

Open the notebook inside:

notebooks/medical_imaging_classification.ipynb

Run cells sequentially to:
- Load dataset
- Fine-tune the model
- Evaluate performance

---

## Model Details

- Architecture: ViT-Base Patch16-224 (HuggingFace)
- Framework: TensorFlow
- Loss Function: Cross-Entropy
- Optimizer: Adam

---

## Evaluation Metrics

- Accuracy
- Classification Report
- Confusion Matrix

---

## Future Work

- Compare against CNN baseline
- Hyperparameter tuning
- Model deployment
