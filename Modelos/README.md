<div align="center">

# 🎓 MACHINE LEARNING SUPERVISADO

### Guía Práctica de Clasificación y Regresión

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Latest-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)

**👨‍🎓 Juan Carlos González** | Universidad ISU | Febrero 2026

</div>

---

## 📋 Descripción

Notebook que implementa y compara **6 algoritmos de Machine Learning supervisado** aplicados a diagnóstico médico:

- **Clasificación**: Detección de cáncer de mama (569 pacientes, 30 features)
- **Regresión**: Predicción de progresión de diabetes (442 pacientes, 10 features)

**Modelos**: Regresión Logística, SVM, Árboles de Decisión, KNN, Redes Neuronales (MLP), Regresión Lineal

---

## 🏆 Resultados Principales

### Modelo Ganador: **SVM Optimizado**

| Métrica | Valor |
|---------|-------|
| **Recall** | **100%** (0 falsos negativos) |
| **Accuracy** | **98.2%** |
| **AUC-ROC** | **0.995** |

### Comparación de Modelos

| Modelo | Recall | Accuracy | Recomendación |
|--------|--------|----------|---------------|
| **SVM (optimizado)** | **100%** | 98.2% | ✅ Producción |
| Regresión Logística | 98.6% | 98.2% | ✅ Respaldo |
| MLP | ~99% | ~98% | ✅ Alternativa |
| Árbol de Decisión | 98.6% | ~97% | ✅ Explicación |
| KNN | ~97% | ~96% | ⚠️ Mejorable |

**Características más importantes**: worst concave points, worst radius, worst texture

---

## 📚 Contenido

1. Estudio de caso y contexto clínico
2. Carga y exploración de datasets (Breast Cancer, Diabetes)
3. Preprocesamiento (StandardScaler, train/test split)
4. Implementación de 6 modelos de clasificación + 1 regresión
5. Visualizaciones 2D con PCA
6. Evaluación: Accuracy, Precision, Recall, F1, ROC-AUC
7. **Técnicas avanzadas**:
   - Validación Cruzada (5-fold)
   - Curvas ROC-AUC
   - Feature Importance
   - Learning Curves
   - Grid Search (optimización de hiperparámetros)

---

## 🚀 Cómo Usar

### Google Colab (Recomendado)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/15Ch5WCzgTMQGa6qmxTntwDuQPug3KQOI?usp=sharing)

### Jupyter Local
```bash
pip install numpy pandas matplotlib scikit-learn
jupyter notebook MachineLearning.ipynb
```

**Ejecutar celdas en orden secuencial**

---

## 🛠️ Requisitos

```
Python >= 3.8
numpy >= 1.21.0
pandas >= 1.3.0
matplotlib >= 3.4.0
scikit-learn >= 1.0.0
```

---

## 🎓 Lecciones Clave

1. **Contexto clínico**: Priorizar Recall (100%) sobre Accuracy en medicina
2. **Optimización**: Grid Search mejoró Recall de 94.4% → 98.6% (+4.2%)
3. **Validación**: 5-fold CV confirma robustez (97.4% ± 1.8%)
4. **Interpretabilidad**: SVM para producción, Árbol para explicación médica

---

## 👨‍🎓 Autor

**Juan Carlos González**  
Universidad del Sur (ISU) | Sistemas Inteligentes

---

## 📚 Recursos Disponibles

### 🔗 Documentación Oficial

<table>
<tr>
<td width="50%">

**Python & Machine Learning**
- [Scikit-learn Documentation](https://scikit-learn.org/stable/user_guide.html) - Guía completa de algoritmos ML
- [Real Python ML Tutorials](https://realpython.com/tutorials/machine-learning/) - Tutoriales prácticos de Python ML
- [Python Machine Learning Book](https://github.com/rasbt/python-machine-learning-book-3rd-edition) - Repositorio con código de ejemplo

</td>
<td width="50%">

**MATLAB & Machine Learning**
- [MATLAB Machine Learning](https://la.mathworks.com/discovery/machine-learning.html) - Introducción a ML con MATLAB
- [Machine Learning in MATLAB](https://www.mathworks.com/help/stats/machine-learning-in-matlab.html) - Documentación oficial
- [MATLAB ML Onramp](https://matlabacademy.mathworks.com/details/machine-learning-onramp/machinelearning) - Curso gratuito de 2 horas

</td>
</tr>
</table>

### 📖 Algoritmos Específicos

- **Support Vector Machines (SVM)**: [MATLAB SVM Discovery](https://la.mathworks.com/discovery/support-vector-machine.html)
- **XGBoost (Gradient Boosting)**:
  - [XGBoost Documentation](https://xgboost.readthedocs.io/en/stable/tutorials/model.html) - Tutoriales oficiales
  - [XGBoost Implementation Guide](https://www.geeksforgeeks.org/machine-learning/implementation-of-xgboost-extreme-gradient-boosting/) - Implementación práctica
- **Modelos de Clasificación**: [Clasificación ML en Español](https://www.immersia.eu/recursos/blog/modelos-de-clasificacion-en-machine-learning) - Guía completa

### 🎓 Cursos y Tutoriales

- [Kaggle Learn](https://www.kaggle.com/learn) - Cursos interactivos gratuitos
- [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) - Curso introductorio de Google
- [fast.ai Practical Deep Learning](https://www.fast.ai/) - Deep Learning práctico
- [Stanford CS229 ML](https://cs229.stanford.edu/) - Curso de Stanford (materiales públicos)

### 📊 Datasets y Práctica

- [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/index.php) - Repositorio de datasets
- [Kaggle Datasets](https://www.kaggle.com/datasets) - Miles de datasets para práctica
- [OpenML](https://www.openml.org/) - Plataforma colaborativa de ML

### 🛠️ Herramientas y Librerías

- [TensorFlow](https://www.tensorflow.org/) - Framework de Deep Learning
- [PyTorch](https://pytorch.org/) - Framework de Deep Learning alternativo
- [Pandas](https://pandas.pydata.org/) - Manipulación de datos
- [Matplotlib](https://matplotlib.org/) - Visualización de datos
- [Seaborn](https://seaborn.pydata.org/) - Visualización estadística

---

**Hecho con ❤️ para fines educativos** | © 2026
