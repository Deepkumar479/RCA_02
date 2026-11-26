# Breast Cancer Classification — Machine Learning Project

An end-to-end Machine Learning project focused on predicting whether a breast tumour is **Malignant or Benign** using the Breast Cancer Wisconsin Diagnostic Dataset.

The project uses supervised machine learning techniques to analyze tumour characteristics and build a classification model that supports accurate predictions.

---

## 📌 Project Overview

Breast cancer is one of the most common types of cancer. Early detection and accurate diagnosis are important for effective treatment.

This project uses the Breast Cancer Wisconsin Diagnostic Dataset to explore tumour-related measurements, identify important features, train classification models, and evaluate their performance.

### Dataset Features

The dataset contains measurements computed from digitized images of fine needle aspirates (FNA) of breast masses.

Features include:

- **Radius:** Mean distance from the centre to points on the perimeter.
- **Texture:** Standard deviation of grey-scale values.
- **Perimeter:** Tumour perimeter measurement.
- **Area:** Tumour area measurement.
- **Smoothness:** Variation in radius lengths.
- **Compactness:** Perimeter² / area − 1.
- **Concavity:** Severity of concave portions of the contour.
- **Concave Points:** Number of concave portions of the contour.
- **Symmetry:** Tumour symmetry measurement.
- **Fractal Dimension:** Measurement of contour complexity.

The dataset includes mean, standard error, and worst values for these characteristics.

### Target Variable

- **Diagnosis (M):** Malignant
- **Diagnosis (B):** Benign

The objective is to classify tumours into the appropriate category based on their diagnostic measurements.

---

## 📂 Dataset

The project uses the **Breast Cancer Wisconsin (Diagnostic) Dataset**, available on Kaggle.

- **Dataset Name:** Breast Cancer Wisconsin (Diagnostic)
- **Source:** Kaggle
- **Dataset Link:** [Breast Cancer Wisconsin Dataset](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data)
- **Format:** CSV
- **Problem Type:** Binary Classification

The dataset contains tumour measurements and corresponding diagnosis labels.

---

## 🚀 Project Objectives

- Perform Exploratory Data Analysis (EDA).
- Understand the distribution of tumour characteristics.
- Identify important features influencing diagnosis.
- Analyze correlations between numerical features.
- Prepare and preprocess the dataset.
- Train supervised machine learning classification models.
- Evaluate model performance using classification metrics.
- Predict whether a tumour is malignant or benign.

---

## 🤖 Machine Learning Workflow

1. **Data Collection:** Load the Breast Cancer Wisconsin dataset.
2. **Data Cleaning:** Handle missing values, duplicate records, and irrelevant columns.
3. **Exploratory Data Analysis:** Analyze distributions, patterns, and feature correlations.
4. **Data Preprocessing:** Encode the target variable and prepare features.
5. **Feature Selection:** Identify relevant features for classification.
6. **Model Training:** Train classification algorithms.
7. **Model Evaluation:** Evaluate predictions using appropriate performance metrics.
8. **Prediction:** Classify new tumour measurements.

---

## 📊 Model Evaluation

The classification models can be evaluated using:

| Metric | Purpose |
|---|---|
| Accuracy | Overall correct predictions |
| Precision | Correct positive predictions |
| Recall | Ability to identify actual positive cases |
| F1-Score | Balance between precision and recall |
| Confusion Matrix | Visualizes correct and incorrect classifications |
| ROC-AUC | Measures classification performance across thresholds |

---

## 📁 Repository Structure

```text
RCA_02/
│
├── data/                    # Dataset files (if included)
├── Project01.ipynb          # Jupyter Notebook
├── requirements.txt         # Python dependencies
├── .gitignore               # Git ignore configuration
└── README.md                # Project documentation
```

*Update the structure according to the actual files in your repository.*

---

## 🛠️ Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical computing
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Scikit-learn** – Machine Learning algorithms
- **Jupyter Notebook** – Development and experimentation

---

## 💻 Local Setup & Execution

### 1. Clone the Repository

```bash
git clone https://github.com/Deepkumar479/RCA_02.git
cd RCA_02
```

### 2. Create a Virtual Environment

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open `Project01.ipynb` and execute the cells sequentially.

---

## ⚠️ Disclaimer

This project is developed for educational and machine learning experimentation purposes only. It is not a substitute for professional medical diagnosis, clinical evaluation, or medical advice.

---

## 👨‍💻 Author

**Deepkumar Sultan**

GitHub: [@Deepkumar479](https://github.com/Deepkumar479)

---

⭐ If you find this project useful, consider giving the repository a star!
