# Pcos_screening_For_PCom-Detection
# Comparative Analysis of CNN and Vision Transformer Architecture with Explainable Attention for Accurate PCOS Screening from Ovarian Ultrasound Images

Here is the official implementation of the paper - **"Comparative Analysis of CNN and Vision Transformer Architecture with Explainable Attention for Accurate PCOS Screening from Ovarian Ultrasound Images."**

This is a comprehensive (leakage-free) pipeline to screen for Polycystic Ovary Syndrome (PCOS) / Polycystic Ovarian Morphology (PCOM) from Ultrasound images. This includes pHash de-duplication, Super Resolution (SR) and training of 15 DL architectures along with XAI.

## 📂 Repository Structure

- **`Pcos_pipeline_base.ipynb`**: This is the main Jupyter notebook which has the entire pipeline.
    - Block 1 (Training & Eval): Data Pre-processing (pHash, SR), Training of 15 models (CNN, Fusion, Transformer), Evaluation (ROC, Confusion matrix etc.) and stat curve.
    - Block 2 (XAI): Grad-CAM, Grad-CAM++ and Attention Rollout for both the CNN and the Transformer.
- **`README.md`** (this file)
- ## ⚙️ Environment + Dependencies

The code was developed/ran in a kaggle env(Tesla T4 / P100 GPU). The main dependencies are:

- **Deep learning framework**: PyTorch 2.x(CUDA 12.1)
- **Libraries**: torchvision, transformers, timm, scikit-learn, scikit-image, pywavelets, imagehash, opencv-python, matplotlib, seaborn, pandas, numpy
- **XAI**: pytorch-grad-cam
- **Reproducibility**: all experiments use a fixed random seed of 42

## 📊 Dataset

All the models were trained/evaluated on publicly available ultrasound datasets:

1. Primary dataset – [Kaggle PCOS-XAI Ultrasound Dataset](https://www.kaggle.com/datasets/ibadeus/pcos-xai-ultrasound-dataset) (11784 images -> 8982 after de-duping)

2. Optional external validation - [2000 Images of Ultrasound for PCOS](https://www.kaggle.com/datasets/shnotweta/2000-images-of-ultrasound-for-pcos)

**Note:** The data-split is group-aware (60% train, 20% val, 20% test) i.e., no near-duplicates between sets.

## 🚀 Usage

1. Clone the repo:


git clone https://github.com/your-username/PCOS-Ultrasound-Pipeline.git
cd PCOS-Ultrasound-Pipeline
