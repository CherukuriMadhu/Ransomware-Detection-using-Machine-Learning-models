# Ransomware Detection using Machine Learning Models

## Overview
This repository contains a collection of datasets, notebooks, and pre‑trained models for detecting ransomware activity using three different machine‑learning approaches:

- **Hybrid** – combines supervised and unsupervised techniques.
- **Supervised** – classic classification using labeled ransomware samples.
- **UnSupervised** – anomaly detection on unlabeled data.

Each approach includes:
- Raw and cleaned CSV datasets.
- Jupyter notebooks illustrating data preprocessing, feature engineering, and model training.
- Serialized model files (.pkl / .joblib).
- Visualisations (heatmaps, dashboards) to explore model performance.

## Repository Structure
`
├─ Hybrid/
│   ├─ cleaned_malware_data.csv
│   ├─ hybrid_Approach_Code.ipynb
│   ├─ hybrid_random_forest.pkl
│   └─ ...
├─ Supervised/
│   ├─ Document.docx
│   ├─ random_forest_malware_model.pkl
│   └─ ...
├─ UnSupervised/
│   ├─ cleaned_ransomware_dataset.csv
│   ├─ isolation_forest_model.joblib
│   └─ ...
└─ README.md   (this file)
`

## Workflow
1. **Data Preparation** – Load the CSV files from the respective folder and apply the standard scaler (standard_scaler.pkl or scaler.pkl).
2. **Feature Engineering** – Use the notebooks to generate additional features (e.g., entropy, byte‑frequency statistics).
3. **Model Training** –
   - *Hybrid*: Trains a Random Forest on combined labeled/unlabeled data.
   - *Supervised*: Trains a classic Random Forest classifier.
   - *UnSupervised*: Trains an Isolation Forest for anomaly detection.
4. **Evaluation** – Run the provided notebooks to view accuracy, ROC curves, and confusion matrices. Visual assets (heatmap.png, hybrid_ransomware_dashboard.png) are included for quick reference.
5. **Inference** – Load the serialized model files and pass new sample features through the scaler and model to obtain a ransomware probability.

## Quick Start
`ash
# Clone the repository (if not already cloned)
git clone https://github.com/CherukuriMadhu/Ransomware-Detection-using-Machine-Learning-models.git
cd Ransomware-Detection-using-Machine-Learning-models

# (Optional) Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate

# Install required packages (see notebook requirements)
pip install -r requirements.txt

# Open a notebook, e.g.,
jupyter notebook Hybrid/hybrid_Approach_Code.ipynb
`

## References & Links
- GitHub repository: https://github.com/CherukuriMadhu/Ransomware-Detection-using-Machine-Learning-models
- Documentation for Scikit‑Learn models: https://scikit-learn.org/stable/

---
*This README was generated automatically to document the ransomware detection project.*
