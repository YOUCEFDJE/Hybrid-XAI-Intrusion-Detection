# Cyberattack Detection Using Artificial Intelligence: A Hybrid and Explainable Framework

This repository contains the official Python implementation of the research paper:
**"Cyberattack Detection Using Artificial Intelligence: A Hybrid and Explainable Framework for Intelligent Intrusion Detection"**
by *DJEGHOUBBI Youcef* and *Korichi Ahmed*.

## 📌 Overview
This framework proposes a latency-constrained cascading architecture for Intrusion Detection Systems (IDS). It dynamically routes network flows between a fast Edge Layer (Random Forest) and a deep Cloud Layer (CNN-LSTM). Furthermore, it utilizes SHAP within the cross-validation loop to perform leakage-free feature pruning and improve adversarial robustness.

## 🚀 Features
- **Tier 1 (Edge):** Low-latency Random Forest screening.
- **Tier 2 (Cloud):** Deep CNN-LSTM inspection for ambiguous flows.
- **Feature Pruning:** SHAP-based dimensionality reduction ($\lambda = 0.01$).
- **Adversarial Evaluation:** Robustness testing against FGSM evasion attacks.

## 🛠️ Installation
To run this code, clone the repository and install the required dependencies:
```bash
git clone [https://github.com/YOUCEFDJE/Hybrid-XAI-Intrusion-Detection.git](https://github.com/YOUCEFDJE/Hybrid-XAI-Intrusion-Detection.git)
cd Hybrid-XAI-Intrusion-Detection
pip install -r requirements.txt
