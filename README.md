# 🤖 Sistemas Inteligentes - Machine Learning

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![.NET](https://img.shields.io/badge/.NET-8.0-purple.svg)](https://dotnet.microsoft.com/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tu-usuario/tu-repo/blob/main/Modelos/ML.ipynb)

> 📚 Proyecto académico de Sistemas Inteligentes - Universidad del Sur (ISU)  
> Implementación práctica de modelos de Machine Learning supervisado y redes neuronales básicas

---

## 📋 Contenido

- [Descripción General](#-descripción-general)
- [Proyectos Incluidos](#-proyectos-incluidos)
- [Instalación y Uso](#-instalación-y-uso)
- [Resultados Destacados](#-resultados-destacados)
- [Tecnologías](#-tecnologías)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Autor](#-autor)

---

## 🎯 Descripción General

Este repositorio contiene dos proyectos complementarios desarrollados para el curso de **Sistemas Inteligentes**:

1. **Modelos de Machine Learning Supervisado** (Python/Jupyter)
2. **Red Neuronal Perceptrón** (C#/.NET)

Ambos proyectos abordan problemas de clasificación con datasets médicos reales, implementando algoritmos desde conceptos básicos hasta técnicas avanzadas de optimización.

---

## 🚀 Proyectos Incluidos

### 1️⃣ Machine Learning Supervisado 📊

**Ubicación**: `Modelos/ML.ipynb`  
**Lenguaje**: Python 3.8+  
**Entorno**: Jupyter Notebook / Google Colab

#### Características:

- ✅ **6 Modelos de Clasificación**:
  - Logistic Regression
  - Support Vector Machine (SVM)
  - Decision Tree
  - K-Nearest Neighbors (KNN)
  - Multi-Layer Perceptron (MLP)
  - Baseline (DummyClassifier)

- ✅ **1 Modelo de Regresión**:
  - Linear Regression

- ✅ **Evaluación Exhaustiva**:
  - Matriz de Confusión
  - Métricas: Accuracy, Precision, Recall, F1-Score
  - Validación Cruzada (5-fold CV)
  - Curvas ROC y AUC
  - Feature Importance
  - Learning Curves
  - Grid Search (optimización de hiperparámetros)

- ✅ **Visualizaciones**:
  - Fronteras de decisión 2D (PCA)
  - Gráficos comparativos de modelos
  - Interpretaciones clínicas

#### Datasets:

| Dataset | Casos | Características | Objetivo |
|---------|-------|-----------------|----------|
| **Breast Cancer Wisconsin** | 569 | 30 | Clasificación: Benigno vs Maligno |
| **Diabetes** | 442 | 10 | Regresión: Progresión de diabetes |

#### Resultados Destacados:

| Modelo | Recall | Accuracy | AUC | Recomendación |
|--------|--------|----------|-----|---------------|
| **SVM (optimizado)** | **100%** | 98.2% | 0.995 | ✅ **Producción** |
| Logistic Regression | 98.6% | 98.2% | 0.995 | ✅ Respaldo |
| MLP | ~99% | ~98% | 0.992 | ✅ Alternativa |

---

### 2️⃣ Red Neuronal Perceptrón 🧠

**Ubicación**: `Perceptron/rnaperceptron/`  
**Lenguaje**: C# (.NET 8.0)  
**Tipo**: Aplicación de consola

#### Características:

- ✅ **Implementación desde cero** (sin librerías de ML)
- ✅ Clasificación binaria de pingüinos (Gentoo vs no-Gentoo)
- ✅ Función de activación sigmoide
- ✅ Entrenamiento con descenso de gradiente
- ✅ Validación cruzada k-fold
- ✅ Cálculo de función de pérdida (MSE)
- ✅ División train/test (80/20)
- ✅ Menú interactivo

#### Dataset:

- **Penguins Size**: 344 pingüinos con características físicas
  - Características: profundidad del pico, longitud de la aleta
  - Objetivo: Clasificar especie Gentoo

#### Funcionalidades:

```
1. Cargar datos desde CSV
2. Dividir datos (train/test)
3. Entrenar perceptrón
4. Probar modelo
5. Validación cruzada
6. Calcular función de pérdida
```

---

## 🛠️ Instalación y Uso

### Requisitos Previos

- **Python**: 3.8 o superior
- **.NET SDK**: 8.0 (solo para Perceptrón)
- **Git**: Para clonar el repositorio

### Proyecto 1: Machine Learning (Python)

#### Opción A: Google Colab (Recomendado)

1. Click en el badge de Colab arriba
2. Ejecuta las celdas en orden
3. ¡Listo! Todas las librerías están preinstaladas

#### Opción B: Local

```bash
# 1. Clonar repositorio
git clone https://github.com/tu-usuario/sistemas-inteligentes-ml.git
cd sistemas-inteligentes-ml

# 2. Crear entorno virtual
python -m venv venv

# 3. Activar entorno
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# 4. Instalar dependencias
pip install -r requirements.txt

# 5. Abrir notebook
jupyter notebook Modelos/ML.ipynb
```

### Proyecto 2: Perceptrón (C#)

```bash
# 1. Navegar al proyecto
cd Perceptron/rnaperceptron

# 2. Compilar
dotnet build

# 3. Ejecutar
dotnet run

# 4. Seguir menú interactivo
```

---

## 📊 Resultados Destacados

### Modelo Ganador: SVM Optimizado

- 🏆 **Recall = 100%** - Detecta TODOS los casos de cáncer
- 🎯 **Accuracy = 98.2%** - Solo 2 errores en 114 predicciones
- 📈 **AUC = 0.995** - Discriminación casi perfecta
- ⚡ **0 Falsos Negativos** - Crítico en diagnóstico médico

### Características Más Importantes

Validado por múltiples modelos:

1. **worst concave points** - Irregularidades del contorno del tumor
2. **worst radius** - Tamaño del núcleo celular
3. **worst texture** - Heterogeneidad de la textura

### Impacto de Optimización

```
Grid Search Results:
├─ SVM: 98.6% → 100% (+1.4%) = 0 falsos negativos
└─ Tree: 94.4% → 98.6% (+4.2%) = ~3 vidas salvadas
```

---

## 💻 Tecnologías

### Python Stack

```
numpy>=1.24.0        # Cálculos numéricos
pandas>=2.0.0        # Manipulación de datos
matplotlib>=3.7.0    # Visualización
scikit-learn>=1.3.0  # Algoritmos de ML
jupyter>=1.0.0       # Notebooks interactivos
```

### C# Stack

```
.NET 8.0             # Framework
System.Linq          # Consultas de datos
CsvHelper            # Lectura de CSV (implícito)
```

---

## 📁 Estructura del Proyecto

```
sistemas-inteligentes-ml/
│
├── 📁 Modelos/
│   └── ML.ipynb                    # Notebook principal (2,835 líneas)
│
├── 📁 Perceptron/
│   └── rnaperceptron/
│       ├── Program.cs              # Punto de entrada
│       ├── Perceptron.cs           # Implementación del algoritmo
│       ├── DataLoader.cs           # Carga de datos
│       ├── Penguin.cs              # Modelo de datos
│       ├── PerceptronPenguins.csproj
│       └── data/
│           └── penguins_size.csv   # Dataset
│
├── 📁 venv/                        # Entorno virtual (no versionado)
├── requirements.txt                # Dependencias Python
├── README.md                       # Este archivo
└── .gitignore                      # Archivos ignorados
```

---

## 📚 Guía de Estudio

El notebook `ML.ipynb` está diseñado como una **guía completa** que incluye:

1. **📖 Teoría**: Explicación conceptual de cada algoritmo
2. **💻 Práctica**: Código comentado paso a paso
3. **📊 Visualización**: Gráficos interpretativos
4. **📋 Análisis**: Interpretación de resultados
5. **💡 Aplicación**: Contexto clínico y toma de decisiones

**Duración estimada**: 3-4 horas de estudio completo

---

## 🎓 Aprendizajes Clave

### Lecciones Técnicas

1. ✅ **Contexto > Accuracy**: En medicina, priorizar Recall (no perder casos críticos)
2. ✅ **Evaluación Multi-métrica**: Accuracy, Precision, Recall, F1, ROC-AUC, CV
3. ✅ **Optimización Crítica**: Hiperparámetros pueden cambiar 4+ puntos de recall
4. ✅ **Validación Rigurosa**: Cross-validation confirma robustez
5. ✅ **Interpretabilidad**: Feature importance valida criterios médicos

### Habilidades Desarrolladas

- 🔹 Implementación de 7 algoritmos de ML
- 🔹 Evaluación exhaustiva de modelos
- 🔹 Visualización de datos y resultados
- 🔹 Optimización de hiperparámetros
- 🔹 Implementación de redes neuronales básicas desde cero (C#)
- 🔹 Documentación técnica profesional

---

## 📝 Cómo Contribuir

Este es un proyecto académico, pero se aceptan sugerencias:

1. Fork el repositorio
2. Crea una rama (`git checkout -b feature/mejora`)
3. Commit cambios (`git commit -m 'Agrega nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/mejora`)
5. Abre un Pull Request

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

---

## 👨‍🎓 Autor

**Juan Carlos González**  
Universidad del Sur (ISU)  
Seminario de Sistemas Inteligentes / Redes Neuronales  
Profesor: Rodolfo Esteban Ibarra

📧 Contacto: [tu-email@ejemplo.com]  
🔗 LinkedIn: [tu-perfil](https://linkedin.com/in/tu-perfil)  
💼 Portfolio: [tu-portfolio](https://tu-portfolio.com)

---

## 🙏 Agradecimientos

- **Universidad del Sur** por la formación académica
- **Prof. Rodolfo Ibarra** por la guía en el curso
- **scikit-learn** por las excelentes herramientas de ML
- Comunidad de **Stack Overflow** y **Kaggle** por recursos educativos

---

## 📖 Referencias

- [scikit-learn Documentation](https://scikit-learn.org/)
- [Breast Cancer Wisconsin Dataset](https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+(Diagnostic))
- [Diabetes Dataset](https://www4.stat.ncsu.edu/~boos/var.select/diabetes.html)
- [Palmer Penguins Dataset](https://github.com/allisonhorst/palmerpenguins)

---

<p align="center">
  <strong>⭐ Si este proyecto te fue útil, considera darle una estrella ⭐</strong>
</p>

<p align="center">
  Made with ❤️ for learning and sharing knowledge
</p>
