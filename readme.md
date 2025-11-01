# ❤️ Heart Disease Prediction Using Machine Learning

## 🧠 Project Overview
This project applies supervised machine learning to predict the likelihood of heart disease based on key medical attributes such as age, cholesterol level, blood pressure, and ECG results.  
The goal is to create an interpretable yet accurate model that can assist in early detection and medical decision-making.

---

## 🚀 How to Run the Notebook
1. Download this repository to your local environment.
2. Open the notebook file (`heart_disease_prediction.ipynb`) using **Jupyter Notebook** or **VS Code**.
3. Make sure you have all required libraries installed (see below).
4. Run all cells sequentially — preprocessing, model training, and evaluation sections will execute automatically.
5. The final output includes performance metrics (accuracy, recall, precision, F1, ROC-AUC) and visual plots.

---

## 📦 Required Libraries
```python
# You can install all dependencies using pip:
pip install numpy pandas matplotlib seabos.makedirs('./artifacts', exist_ok=True)orn scikit-learn
```

## 📊 Dataset Source
Kaggle – [Heart Disease UCI Dataset](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset)



## 📁 File Descriptions

| File Name | Description |
|------------|-------------|
| `assignment1.ipynb` | Jupyter Notebook containing data analysis, preprocessing, and model training |
| `Report.pdf` | Final summarized report of model performance and insights |
| `scaler.pkl` | Saved standard scaler used to normalize numerical features |
| `encoder.pkl` | Saved one-hot encoder used for categorical features |
| `feature_names.pkl` | Stores feature order and names after preprocessing |
| `X_train.npy`, `X_test.npy` | Scaled and preprocessed training/testing feature matrices |
| `y_train.npy`, `y_test.npy` | Target labels for training and testing sets |
| `README.md` | Overview and documentation of the project structure and usage |

