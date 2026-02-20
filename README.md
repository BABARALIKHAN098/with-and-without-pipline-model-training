# Titanic Survival Prediction: Pipeline vs. Non-Pipeline Workflow

An SEO-optimized machine learning project demonstrating the comparison between manual preprocessing workflows and automated **Scikit-learn Pipelines**. This project uses the classic **Titanic dataset** to predict passenger survival while highlighting the efficiency and scalability of using production-ready ML pipelines.

## 🚀 Project Overview

In this project, we explore two different approaches to building a machine learning model:
1. **Without Pipeline**: A step-by-step manual approach to data cleaning, imputation, encoding, and scaling.
2. **With Pipeline**: A streamlined, modular approach using `sklearn.pipeline`, which is essential for avoiding data leakage and building robust production models.

The project achieves survival prediction using a **Decision Tree Classifier**, comparing the implementation complexity and maintainability of both methods.

## ✨ Key Features

- **End-to-End Machine Learning Workflow**: From raw CSV data to a serialized model.
- **Data Preprocessing & Cleaning**: Handling missing values in `Age` and `Embarked` columns.
- **Feature Engineering**: Handling categorical data via **One-Hot Encoding**.
- **Model Serialization**: Saving trained pipelines as `.pkl` files for easy deployment.
- **Comparative Analysis**: Clear visual and code-based comparison of Pipelineless vs. Pipeline-based development.

## 🛠️ Technology Stack

- **Languge**: Python 3.x
- **Libraries**: 
  - `Pandas`: Data manipulation and analysis.
  - `NumPy`: Numerical operations.
  - `Scikit-learn`: Model training, preprocessing, and pipeline management.
  - `Pickle`: Model serialization.
- **Environment**: Jupyter Notebooks.

## 📁 Project Structure

```text
├── models/                     # Saved model versions
├── pipe.pkl                    # Serialized Scikit-learn Pipeline
├── predit_with_pipline.ipynb   # Inference notebook using the pipeline
├── train.csv                   # Titanic training dataset
├── with_pipline.ipynb          # Model training workflow using Pipelines
└── without_pipline_model_training.ipynb # Manual preprocessing workflow
```

## ⚙️ Installation & Usage

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/titanic-pipeline-comparison.git
   cd titanic-pipeline-comparison
   ```

2. **Install dependencies**:
   ```bash
   pip install pandas numpy scikit-learn
   ```

3. **Run the Notebooks**:
   Open Jupyter Notebook or VS Code and run `with_pipline.ipynb` to see the automated workflow or `without_pipline_model_training.ipynb` for the manual steps.

## 📊 Dataset Information

The project uses the **Titanic: Machine Learning from Disaster** dataset from Kaggle.
- **Target Variable**: `Survived` (0 = No, 1 = Yes)
- **Features**: `Pclass`, `Sex`, `Age`, `SibSp`, `Parch`, `Fare`, `Embarked`.

## 📈 SEO Highlights

- **Keywords**: Machine Learning Pipeline, Scikit-learn Tutorial, Titanic Survival Prediction, Data Preprocessing Python, Scikit-learn Pipeline vs manual, Data Cleaning ML.
- **Optimized Headings**: Structured H1-H3 hierarchy for better indexability.
- **Descriptive Alt Text**: (If images are added later).

---
*Created as part of the "100 Days of Machine Learning" challenge.*
