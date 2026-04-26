# 🧠 Deep Learning for Perception (CS4045)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)
![PyTorch](https://img.shields.io/badge/PyTorch-1.x-red.svg)
![Jupyter](https://img.shields.io/badge/Notebooks-Jupyter-orange.svg)

A comprehensive portfolio of deep learning implementations covering fundamental to advanced tasks in computer vision, natural language processing, and predictive modeling. This project emphasizes systematic experimentation, architectural comparisons, and performance evaluation across diverse datasets.

---

## 🚀 Project Overview

This repository contains a series of five major deep learning projects, each focusing on a distinct domain of AI. Each task includes rigorous Exploratory Data Analysis (EDA), model architecture design, and comparative analysis.

### 📋 Table of Contents
1. [Linear Regression Analysis](#1-linear-regression-analysis)
2. [ANN & CNN (CIFAR-10)](#2-ann--cnn-cifar-10)
3. [NLP & Sentiment Analysis](#3-nlp--sentiment-analysis)
4. [Waste Detection & Segmentation](#4-waste-detection--segmentation)
5. [Urdu Poetry Generation](#5-urdu-poetry-generation)

---

## 📊 1. Linear Regression Analysis
**Dataset:** California Housing Dataset
- **Objective:** Predict housing prices using single-column and multi-column regression.
- **Key Implementations:**
  - Custom EDA using **NumPy** (manual computation of skewness, correlation, and heatmaps).
  - Comparison between **Linear Regression** and **SGD Regressor**.
  - Polynomial feature expansion to analyze overfitting.
  - **Metrics:** MSE, MAE, R², RMSE with 5-fold cross-validation.

## 🖼️ 2. ANN & CNN (CIFAR-10)
**Dataset:** CIFAR-10
- **Objective:** Image classification without using pre-trained models.
- **Key Implementations:**
  - Fully-connected **Artificial Neural Networks (ANN)**.
  - Custom **Convolutional Neural Networks (CNN)**.
  - Techniques: Data augmentation, Dropout, Batch Normalization.
  - **Result:** Achieved **≥70% test accuracy** through hyperparameter optimization.

## 📝 3. NLP & Sentiment Analysis
**Domain:** Financial Text Data
- **Objective:** Topic modeling and sentiment classification.
- **Key Implementations:**
  - **LDA Topic Modeling** with coherence score evaluation.
  - Sentiment Pipeline comparison:
    1. **FinBERT** (Fine-tuned BERT for Finance).
    2. **Zero-Shot/Few-Shot LLMs**.
    3. **RAG-enhanced LLM** using **FAISS** vector database.
  - Preprocessing: Tokenization, Stopword removal, Lemmatization.

## ♻️ 4. Waste Detection & Segmentation
**Dataset:** TACO (Trash Annotations in Context)
- **Objective:** Object detection and semantic segmentation for waste management.
- **Key Implementations:**
  - **YOLOv8:** Real-time object detection for 5 most frequent waste classes.
  - **U-Net:** Custom architecture for pixel-level semantic segmentation.
  - Augmentation: Mosaic, Color Jitter, Flips.
  - **Metrics:** mAP@50-95, IoU, Dice Score.

## ✍️ 5. Urdu Poetry Generation
**Domain:** Sequence Modeling
- **Objective:** Generative AI for Urdu linguistic structures.
- **Key Implementations:**
  - Architectures: **Simple RNN**, **LSTM**, and **Transformers**.
  - Optimizer Comparison: Adam, RMSprop, SGD.
  - Decoding Strategies: Temperature-based sampling (0.7, 1.0, 1.3).
  - **Evaluation:** Perplexity, fluency, and poetic coherence analysis.

---

## 🛠️ Technical Stack

- **Core:** Python, NumPy, Matplotlib, Seaborn.
- **Frameworks:** TensorFlow/Keras, PyTorch.
- **NLP:** HuggingFace Transformers, NLTK, Gensim.
- **CV:** Ultralytics (YOLOv8), OpenCV.
- **Tools:** Jupyter Notebooks, FAISS (Vector DB), LaTeX (Reporting).

---

## 📂 Repository Structure

- `notebookf7973faf2d.ipynb`: Main implementation notebook.
- `Summary.txt`: Technical executive summary.
- `Deep Learning for Perception-Semester Project.pdf`: Formal research report.
- `checkpoints/`: Model weights and training logs (if applicable).

---

## ⚙️ Setup & Usage

1. **Clone the repo:**
   ```bash
   git clone <repository-url>
   ```
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the Notebooks:**
   Open `notebookf7973faf2d.ipynb` in Jupyter or Google Colab to reproduce results.

---

*Developed as part of the CS4045: Deep Learning for Perception curriculum.*
