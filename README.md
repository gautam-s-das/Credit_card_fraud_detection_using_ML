# Credit Card Fraud Detection using Machine Learning

Fraud detection is a crucial challenge in the digital payments industry. This project builds a machine learning model to identify fraudulent credit card transactions and minimize financial loss.  
We use a real anonymized dataset containing credit card transactions and apply advanced ML techniques to detect fraud effectively.

---

## 🚀 Project Objectives
- Analyze transaction data and explore class imbalance
- Preprocess and scale numerical features
- Compare different ML classification models
- Handle extreme data imbalance using SMOTE / undersampling
- Evaluate model using precision, recall, F1-score, AUC-ROC

---

## 📊 Dataset Information
- Source: Kaggle – Credit Card Fraud Detection Dataset (European cardholder transactions)
- Total Transactions: 284,807  
- Fraudulent Transactions: 492  
- Class Distribution:
  - **0 → Legitimate**
  - **1 → Fraud**
- Highly imbalanced dataset

> All original features (`V1` to `V28`) are PCA-transformed for privacy.

---

## 🧠 Machine Learning Models Used
- Logistic Regression
- Random Forest Classifier
- XGBoost / Gradient Boosting
- Decision Tree
- SVM (optional)
- Neural Network (optional)

---

## 🛠️ Tech Stack
| Component | Tools Used |
|----------|------------|
| Language | Python |
| Libraries | Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn |
| Imbalance Handling | SMOTE / Random Under Sampling |
| Metrics | Confusion Matrix, ROC Curve, F1-Score |

---

## 📌 Workflow
1. Import and explore dataset
2. Data preprocessing & feature scaling
3. Train-test splitting
4. Apply sampling techniques
5. Model training & comparison
6. Evaluation and visualization
7. Fraud prediction on unseen data

---

## 📈 Model Evaluation
Key focus on:
- **Recall (minimize false negatives)**  
- **AUC-ROC score**

> Because missing a fraud is more harmful than incorrectly flagging a valid transaction.

---

## 📝 Results & Insights
- Balanced sampling improves detection, but overfitting must be monitored
- Ensemble models (Random Forest / XGBoost) show best performance
- Fraud transactions are extremely rare — tuning threshold is important

---

## 📦 Project Structure
