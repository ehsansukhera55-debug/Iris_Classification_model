# Iris Flower Classification API

A machine learning project that classifies Iris flowers into three species (**Setosa**, **Versicolor**, and **Virginica**) based on sepal and petal measurements. This project demonstrates a full end-to-end workflow: from data pre-processing and training to model serialization and deployment readiness.

## 🚀 Features
* **Machine Learning:** Uses a Random Forest Classifier for high-accuracy predictions.
* **Pre-processing:** Implements standard scaling for feature normalization.
* **Serialized Model:** Includes pre-trained `.pkl` files for instant inference.
* **Scalable:** Built with a structure ready for integration into a FastAPI or Flask app.

## 📊 Dataset
The project uses the classic **Iris Dataset** (available on Kaggle), which contains 150 samples with four features:
1. Sepal Length (cm)
2. Sepal Width (cm)
3. Petal Length (cm)
4. Petal Width (cm)

## 🛠️ Tech Stack
* **Python** (Core logic)
* **Scikit-learn** (ML algorithms & evaluation)
* **Pandas** (Data manipulation)
* **Joblib** (Model saving/loading)

## 📁 Project Structure
```text
├── model/
│   ├── iris_rf_model.pkl    # Trained Random Forest model
│   └── iris_scaler.pkl      # Scaler used during training
├── iris_classification.py                  # Script for training and evaluation
└── README.md                # Project documentation
