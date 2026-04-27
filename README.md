# 🫀 Heart Disease Classifier — ML Exercise
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sarasanchezes-bot/ml-heart-disease-classifier/blob/main/heart_disease_classifier_ipynb.ipynb)

## 📌 Descripción
Proyecto de clasificación con Machine Learning que predice el riesgo de enfermedad cardíaca comparando 6 algoritmos y seleccionando el mejor por accuracy. Incluye interfaz interactiva con `ipywidgets`.

**Dataset:** [Heart Disease — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/45/heart+disease)  
**Registros:** 297 pacientes | **Variables:** 13 clínicas

---

## ⚙️ Pipeline
- ✅ Carga de datos desde UCI Repository
- ✅ Manejo de valores nulos
- ✅ Codificación binaria del target
- ✅ División 70% entrenamiento / 30% prueba
- ✅ Normalización de datos (StandardScaler)
- ✅ Comparación de 6 algoritmos
- ✅ Métricas: Accuracy, Precision, Recall, F1-Score
- ✅ Matriz de confusión
- ✅ Interfaz interactiva con ipywidgets

---

## 🚀 Cómo ejecutar
1. Abrir en Google Colab
2. Ejecutar todas las celdas en orden
3. Ingresar los datos del paciente en la interfaz
4. Hacer clic en **Predecir**

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange)
![Google Colab](https://img.shields.io/badge/Google-Colab-yellow)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## 📌 Description
Machine learning classification project that predicts heart disease risk using 6 algorithms and selects the best one based on accuracy. Built with an interactive UI using `ipywidgets`.

**Dataset:** [Heart Disease — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/45/heart+disease)  
**Records:** 297 patients | **Features:** 13 clinical variables

---

## 🏆 Model Comparison

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| **Naive Bayes** ✅ | **0.8778** | **0.8780** | **0.8571** | **0.8675** |
| Random Forest | 0.8556 | 0.8718 | 0.8095 | 0.8395 |
| KNN | 0.8556 | 0.9143 | 0.7619 | 0.8312 |
| Logistic Regression | 0.8444 | 0.8684 | 0.7857 | 0.8250 |
| SVM | 0.8333 | 0.8857 | 0.7381 | 0.8052 |
| Decision Tree | 0.7444 | 0.7714 | 0.6429 | 0.7013 |

> 🥇 Best model: **Naive Bayes** with 87.78% accuracy

---

## 📊 Confusion Matrix

![Confusion Matrix](confusion_matrix.png)

---

## ⚙️ Pipeline
- ✅ Data loading from UCI Repository
- ✅ Null value handling
- ✅ Binary target encoding
- ✅ 70/30 train-test split
- ✅ Feature normalization (StandardScaler)
- ✅ 6-algorithm comparison
- ✅ Metrics: Accuracy, Precision, Recall, F1-Score
- ✅ Confusion matrix
- ✅ Interactive UI with ipywidgets

---

## 🖥️ Interface Features
| Button | Function |
|---|---|
| 🔍 Predecir | Runs prediction with entered values |
| 🗑️ Borrar | Clears all input fields |
| 📋 Instrucciones | Shows usage guide |
| ❌ Salir | Closes the interface |

---

## 🚀 How to Run
1. Open in Google Colab
2. Run all cells in order
3. Enter patient data in the UI
4. Click **Predecir**

---

## 🛠️ Tech Stack
`Python` `Scikit-learn` `Pandas` `NumPy` `Matplotlib` `Seaborn` `ipywidgets` `Google Colab`

---

## 👩‍💻 Author
**Sara Sanchez** — Systems Engineering Student  
Universidad Católica Luis Amigó, Medellín 🇨🇴  
[GitHub](https://github.com/sarasanchezes-bot)
