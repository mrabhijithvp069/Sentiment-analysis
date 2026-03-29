# 📘 Sentiment Analysis Project

## 🎯 Objective
Develop machine learning models to classify emotions in text samples using a given dataset.  
This project demonstrates text preprocessing, feature extraction, model training, and evaluation in a beginner‑friendly way.

---

## 📂 Dataset
The dataset is provided via Google Drive. Download and place it in your working directory before running the notebook.

---

## 🛠️ Key Components

### 1. Loading and Preprocessing (3 marks)
- Load the dataset using **pandas**.
- Preprocess text:
  - Lowercasing
  - Removing punctuation/numbers
  - Tokenization
  - Stopword removal
- **Impact:** These steps reduce noise and improve model performance by focusing on meaningful words.

### 2. Feature Extraction (2 marks)
- Used **TF-IDF Vectorizer** from scikit‑learn.
- TF-IDF converts text into numerical features by giving higher weight to rare but important words.

### 3. Model Development (2 marks)
- Trained two models:
  - **Naive Bayes (MultinomialNB)**
  - **Support Vector Machine (LinearSVC)**

### 4. Model Comparison (2 marks)
- Evaluated using **Accuracy** and **F1-score**.
- **Naive Bayes:** Simple, fast, effective for text classification.  
- **SVM:** More powerful, often achieves higher accuracy but slower to train.  
- Comparison helps decide which model is better suited for emotion classification.

### 5. Timely Submission (1 mark)
- Notebook is well‑structured, beginner‑friendly, and submitted on GitHub.

---

## 📊 Results
- Both models were evaluated on test data.
- Metrics (Accuracy & F1-score) are printed in the notebook for comparison.

---
