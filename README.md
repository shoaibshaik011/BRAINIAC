# 🧠 Brainiac

> AI-Powered Brain Tumor Detection, Segmentation, Explainability, and Risk Prediction using Deep Learning and Counterfactual Analysis.

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Deep%20Learning-orange.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green.svg)
![License](https://img.shields.io/badge/License-MIT-lightgrey.svg)

---

# 📌 Overview

Brainiac is an end-to-end AI system for brain tumor analysis from MRI scans.

Unlike traditional classifiers that only predict whether a tumor exists, Brainiac also explains **why** the prediction was made and estimates the confidence of the prediction using counterfactual analysis.

The project combines medical image processing, deep learning, explainable AI, and risk prediction into a single pipeline.

---

# ✨ Features

- 🧠 Brain Tumor Segmentation
- 🔍 Tumor Classification
- 📊 Counterfactual Explainability
- 📈 Confidence Estimation
- ⚠️ Risk Prediction
- 📐 MRI Preprocessing
- 📋 Feature Extraction
- 💡 Explainable AI Pipeline

---

# 🏗 Project Pipeline

```
MRI Scan
    │
    ▼
Preprocessing
    │
    ▼
Tumor Segmentation
    │
    ▼
Tumor Classification
    │
    ▼
Counterfactual Generation
    │
    ▼
Feature Extraction
    │
    ▼
Risk Prediction
    │
    ▼
Explainable Output
```

---

# 🛠 Tech Stack

- Python
- TensorFlow / Keras
- NumPy
- OpenCV
- Scikit-Learn
- Matplotlib
- Jupyter Notebook

---

# 📂 Project Structure

```
BRAINIAC
│
├── code/
│   ├── preprocessing.ipynb
│   ├── segmentation.ipynb
│   ├── classification.ipynb
│   ├── counterfactuals.ipynb
│   ├── risk_model.ipynb
│   └── feature_tables.ipynb
│
├── data/
│
├── .gitignore
│
└── README.md
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/shoaibshaik011/BRAINIAC.git
```

Go into the project

```bash
cd BRAINIAC
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# ▶ Running the Project

Open the notebooks inside the **code/** folder and execute them in the following order:

1. preprocessing.ipynb
2. segmentation.ipynb
3. classification.ipynb
4. counterfactuals.ipynb
5. feature_tables.ipynb
6. risk_model.ipynb

---

# 📊 Model Pipeline

```
MRI Image
      │
      ▼
Preprocessing
      │
      ▼
Segmentation Model
      │
      ▼
Tumor Mask
      │
      ▼
Classification
      │
      ▼
Counterfactual Analysis
      │
      ▼
Feature Engineering
      │
      ▼
Risk Prediction
```

---

# 🔬 Explainability

Brainiac integrates explainable AI techniques by generating counterfactual MRI samples and analyzing the sensitivity of predictions.

This helps estimate:

- Prediction confidence
- Decision stability
- Risk level
- Model reliability

---

# 📈 Future Improvements

- Streamlit Web Application
- Grad-CAM Visualization
- Attention Maps
- Clinical Dashboard
- Multi-class Tumor Detection
- 3D MRI Visualization
- Docker Deployment

---

# 👨‍💻 Author

**Mohammed Shoaibulla Shaik**

- GitHub: https://github.com/shoaibshaik011
- LinkedIn: https://www.linkedin.com/in/shoaib-shaik/

---

# ⭐ If you found this project useful

Please consider giving it a ⭐ on GitHub.
