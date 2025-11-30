# Credit Card Anomaly Detection (Unsupervised Machine Learning)

This project uses unsupervised machine learning to detect unusual or potentially fraudulent credit card transactions. The Kaggle “Credit Card Fraud Detection” dataset is used, but the fraud labels remain hidden during training to simulate a real-world scenario where anomalies must be detected without prior labels.

---

## Overview

The dataset is highly imbalanced, with fraudulent transactions representing only 0.17% of all records. Because fraud patterns constantly evolve, unsupervised anomaly detection is an effective approach for identifying suspicious activity without relying on labeled data.

This project includes:
- Exploratory data analysis
- Data preprocessing and scaling
- Unsupervised anomaly detection models
- Evaluation using hidden fraud labels
- Insights into detected anomalies

---

## Project Goals

- Detect anomalies using Isolation Forest and optionally Autoencoders.
- Explore transaction behavior (Amount, Time, PCA-based features).
- Build a complete unsupervised anomaly detection pipeline.
- Evaluate performance with precision, recall, F1-score, and PR curves.
- Understand challenges associated with imbalanced datasets.

---

## How to Run the Project

1. Install the project dependencies by running:

   `pip install -r requirements.txt`

2. Download the Kaggle dataset and place it in the following directory:

   `data/creditcard.csv`

3. Open and execute the notebook:

   `creditcard_anomaly_detection.ipynb`

The notebook contains all steps: exploration, preprocessing, modeling, scoring, evaluation, and conclusions.

---

## Methods Used

### Isolation Forest
A tree-based model that isolates anomalies by generating random splits. Anomalous transactions are easier to isolate and receive higher anomaly scores.

### Autoencoder (Optional)
A neural network that learns to reconstruct normal transactions. Higher reconstruction errors indicate anomalies. This method can capture more complex transaction patterns.

---

## Evaluation Metrics

Because fraud is extremely rare, accuracy is not meaningful. The following metrics are used instead:

- Precision: How many flagged anomalies are true fraud cases.
- Recall: How many actual fraud cases were detected.
- F1-score: Balance between precision and recall.
- Confusion Matrix: Visual breakdown of detection results.
- Precision–Recall Curve and Average Precision (AP): Suitable for imbalanced data.

---

## Key Findings

- Isolation Forest performs well as a baseline and detects many fraud cases without labels.
- Autoencoders may improve performance by learning deeper behavioral patterns.
- The anomaly threshold significantly affects how many fraud cases are detected.
- Unsupervised learning is effective for detecting evolving fraud patterns.

---

## Technologies Used

- Python
- NumPy, Pandas
- Matplotlib, Seaborn
- Scikit-learn
- TensorFlow / Keras (optional Autoencoder)
- Jupyter Notebook

---

## Conclusion

This project demonstrates a complete end-to-end unsupervised anomaly detection workflow for credit card fraud detection. By training models without labels and evaluating them afterward, the project reflects real-world fraud detection challenges whe
