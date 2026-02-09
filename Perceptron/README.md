<div align="center">

# 🧠 RED NEURONAL PERCEPTRÓN

### Implementación desde Cero en C#/.NET

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![C#](https://img.shields.io/badge/C%23-11.0-239120?style=for-the-badge&logo=c-sharp&logoColor=white)](https://docs.microsoft.com/en-us/dotnet/csharp/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![Neural Network](https://img.shields.io/badge/Neural%20Network-Perceptron-orange?style=for-the-badge&logo=brain&logoColor=white)](#)

<br>

### 🐧 Clasificación Binaria de Pingüinos

**Estudio de Caso: Clasificación de Especies (Gentoo vs No-Gentoo)**

---

### 👨‍🎓 **Autor**

**Juan Carlos González**
*Implementación de Redes Neuronales*
**Universidad ISU**
📅 Febrero 2026

<br>

---

## 🎯 Objetivos de Aprendizaje

<table>
<tr>
<td width="50%">

---

## 📚 Contenido del Proyecto

<table>
<tr>
<td width="33%">

<br>

---

### 📖 Dirigido a

Estudiantes de ciencias de la computación, ingeniería y áreas afines que desean comprender los fundamentos de las redes neuronales mediante implementación práctica.

<br>

</div>

---

</div>

<br>

## 🚀 Introducción

> **¿Qué es un Perceptrón?**
> El perceptrón es la **primera red neuronal artificial** creada por Frank Rosenblatt en 1958. Es un clasificador lineal binario que aprende a separar datos mediante un algoritmo de aprendizaje supervisado.

Este proyecto implementa un **perceptrón simple desde cero en C#** sin utilizar librerías de Machine Learning. El modelo clasifica pingüinos basándose en dos características morfológicas:

- 📏 **Profundidad del pico** (Bill Depth)
- 📐 **Longitud de la aleta** (Flipper Length)

**Objetivo**: Distinguir entre pingüinos **Gentoo** (clase 1) y **No-Gentoo** (Adelie/Chinstrap, clase 0).

<div align="center">

### ⚡ Características Principales

|  🎯 Sin Librerías ML  | 🧮 Matemáticas Puras | 📊 Evaluación Completa | 🎓 Fines Educativos |
| :--------------------: | :-------------------: | :---------------------: | :-----------------: |
| Implementación manual | Descenso de gradiente |   Validación cruzada   | Código documentado |

</div>

---

## 📂 Estructura del Proyecto

```
perceptron-penguins/
│
├── rnaperceptron/
│   ├── DataLoader.cs         # Carga datos de pingüinos desde CSV
│   ├── Penguin.cs            # Clase modelo para representar pingüinos
│   ├── Perceptron.cs         # Implementación del algoritmo de perceptrón
│   └── Program.cs            # Punto de entrada con menú interactivo
│
├── data/
│   └── penguins_size.csv     # Dataset Palmer Penguins
│
├── bin/Debug/net8.0/         # Binarios compilados
├── obj/                      # Archivos intermedios de compilación
│
├── PerceptronPenguins.csproj # Archivo de proyecto .NET
├── PerceptronPenguins.sln    # Solución de Visual Studio
└── README.md                 # Este archivo
```

### 🗂️ Descripción de Archivos Principales

#### **`Program.cs`**

- Punto de entrada principal de la aplicación
- Implementa un **menú interactivo** por consola con 7 opciones
- Gestiona el flujo de trabajo: cargar → dividir → entrenar → evaluar
- Manejo de rutas de archivos y validaciones de entrada

#### **`Perceptron.cs`**

- **Núcleo del algoritmo**: Implementación completa del perceptrón
- **Funciones clave:**
  - `Paso()`: Función de activación escalón (step function)
  - `F()`: Combinación lineal de características
  - `Clasificar()`: Predicción binaria (0 o 1)
  - `Entrenar()`: Algoritmo de aprendizaje supervisado con descenso de gradiente
  - `Probar()`: Evaluación del modelo con métricas de accuracy
  - `ValidacionCruzada()`: Implementación de k-fold cross-validation
  - `CalcularLoss()`: Función de pérdida (Error Cuadrático Medio)

#### **`DataLoader.cs`**

- Carga y parseo de archivos CSV
- Filtrado de datos faltantes (valores "NA")
- Conversión de tipos de datos con `CultureInfo.InvariantCulture`
- Validación de integridad de datos

#### **`Penguin.cs`**

- Modelo de datos que representa un pingüino
- **Propiedades:**
  - `Species`: Especie del pingüino (string)
  - `BillDepthMm`: Profundidad del pico en mm (double)
  - `FlipperLengthMm`: Longitud de la aleta en mm (double)

#### **`penguins_size.csv`**

- Dataset Palmer Penguins con información morfológica
- Contiene múltiples especies (Adelie, Chinstrap, Gentoo)
- Características numéricas para clasificación

---

### 🏗️ Arquitectura de Clases

```mermaid
classDiagram
    class Program {
        +Main(args)
        -MostrarMenu()
        -CargarDatos()
        -DividirDatos()
    }
  
    class Perceptron {
        +Paso(x) int
        +F(x, w1, w2, b) double
        +Clasificar(x, w1, w2, b) int
        +Entrenar(datos, iteraciones, lr)
        +Probar(data, w1, w2, b)
        +ValidacionCruzada(datos, folds, epocas, lr)
        +CalcularLoss(datos, w1, w2, b) double
    }
  
    class DataLoader {
        +CargarDatos(path) List~Penguin~
    }
  
    class Penguin {
        +string Species
        +double BillDepthMm
        +double FlipperLengthMm
    }
  
    Program --> Perceptron : usa
    Program --> DataLoader : usa
    DataLoader --> Penguin : crea
    Perceptron --> Penguin : clasifica
```

---

## 🧮 Fundamentos Matemáticos

<div align="center">

### 🎯 Arquitectura del Perceptrón

```mermaid
graph LR
    A["🔢 Input<br/>x₁: Bill Depth<br/>x₂: Flipper Length"] --> B["⚖️ Combinación Lineal<br/>z = w₁·x₁ + w₂·x₂ + b"]
    B --> C["⚡ Función de Activación<br/>f(z) = step(z)"]
    C --> D{"🔍 Decisión"}
    D -->|"z ≥ 0"| E["✅ Output: 1<br/>(Gentoo)"]
    D -->|"z < 0"| F["❌ Output: 0<br/>(No-Gentoo)"]
  
    style A fill:#E3F2FD,stroke:#1976D2,stroke-width:3px
    style B fill:#FFF9C4,stroke:#F57C00,stroke-width:3px
    style C fill:#F3E5F5,stroke:#7B1FA2,stroke-width:3px
    style D fill:#FFE0B2,stroke:#E64A19,stroke-width:3px
    style E fill:#C8E6C9,stroke:#388E3C,stroke-width:3px
    style F fill:#FFCDD2,stroke:#D32F2F,stroke-width:3px
```

</div>

### 📐 1. Combinación Lineal

<div align="center">

**z = w₁·x₁ + w₂·x₂ + b**

</div>

|   Variable   | Descripción                 | Valor Inicial |
| :-----------: | :--------------------------- | :-----------: |
| **w₁** | Peso de profundidad del pico |      0.0      |
| **w₂** | Peso de longitud de la aleta |      0.0      |
| **x₁** | BillDepthMm (entrada)        |   Variable   |
| **x₂** | FlipperLengthMm (entrada)    |   Variable   |
|  **b**  | Sesgo (bias)                 |      0.0      |

### ⚡ 2. Función de Activación (Escalón)

```python
f(z) = { 1  si z ≥ 0  →  Clase Gentoo
       { 0  si z < 0  →  Clase No-Gentoo
```

### 🔄 3. Regla de Aprendizaje (Descenso de Gradiente)

<table>
<tr>
<td width="50%">

> **α (alpha)**: Tasa de aprendizaje - Controla el tamaño del paso en cada actualización

### 🔄 Proceso de Entrenamiento del Perceptrón

```mermaid
flowchart LR
    A[Input: x1, x2] --> B[Combinacion Lineal: z = w*x + b]
    B --> C{Funcion Activacion: f z}
    C -->|z mayor o igual 0| D[Output: 1 - Gentoo]
    C -->|z menor 0| E[Output: 0 - No-Gentoo]
    D --> F{Correcto?}
    E --> F
    F -->|Error| G[Ajustar Pesos: w +- x*alpha]
    F -->|Correcto| H[Siguiente]
    G --> H
    H --> I{Mas epocas?}
    I -->|Si| A
    I -->|No| J[Fin Entrenamiento]
  
    style A fill:#E8F4F8
    style C fill:#FFF9C4
    style D fill:#C8E6C9
    style E fill:#FFCDD2
    style G fill:#FFE0B2
    style J fill:#90CAF9
```

### 🀽� 4. Función de Pérdida (Error Cuadrático Medio)

<div align="center">

**Loss = (1/n) Σ(yᵢ - ŷᵢ)²**

Mide la diferencia entre predicciones y valores reales

</div>

### 🔀 Validación Cruzada K-Fold

```mermaid
graph TB
    subgraph "K-Fold Cross Validation k=5"
    A[Dataset Completo] --> B1[Fold 1: Test]
    A --> B2[Fold 2: Train]
    A --> B3[Fold 3: Train]
    A --> B4[Fold 4: Train]
    A --> B5[Fold 5: Train]
  
    B1 --> C1[Iteracion 1]
    B2 --> C1
    B3 --> C1
    B4 --> C1
    B5 --> C1
  
    C1 --> D1[Accuracy: 94.12%]
  
    A2[Dataset] --> E2[Fold 1: Train]
    A2 --> E3[Fold 2: Test]
    A2 --> E4[Fold 3: Train]
    A2 --> E5[Fold 4: Train]
    A2 --> E6[Fold 5: Train]
  
    E2 --> F2[Iteracion 2]
    E3 --> F2
    E4 --> F2
    E5 --> F2
    E6 --> F2
  
    F2 --> G2[Accuracy: 96.08%]
  
    G2 --> H[Promedio Final]
    D1 --> H
    H --> I[Accuracy: 95.32% +- 1.24%]
    end
  
    style A fill:#E1F5FE
    style B1 fill:#FFCDD2
    style B2 fill:#C8E6C9
    style I fill:#FFD54F
```

---

## ⚙️ Funcionalidades del Sistema

<div align="center">

### 💻 Menú Interactivo de 7 Opciones

![Menu](https://img.shields.io/badge/Interfaz-Consola%20Interactiva-blue?style=for-the-badge)

</div>

El programa ofrece un **menú interactivo por consola** con las siguientes funcionalidades:

### 🔄 Flujo de Trabajo del Sistema

```mermaid
flowchart TD
    A[Inicio] --> B{1. Cargar CSV}
    B --> C[Datos Cargados]
    C --> D{2. Dividir Datos}
    D --> E[80% Entrenamiento - 20% Prueba]
    E --> F{3. Entrenar Perceptron}
    F --> G[Ajustar Pesos: w1, w2, b]
    G --> H{4. Probar Modelo}
    H --> I[Calcular Accuracy]
    I --> J{5. Validacion Cruzada?}
    J -->|Si| K[K-Fold CV]
    J -->|No| L{6. Calcular Loss?}
    K --> L
    L -->|Si| M[Error MSE]
    L -->|No| N[Fin]
    M --> N
  
    style A fill:#90EE90
    style C fill:#87CEEB
    style E fill:#FFD700
    style G fill:#FFA500
    style I fill:#98FB98
    style N fill:#FF6B6B
```

---

### 1️⃣ **Cargar Datos**

- Lee el archivo CSV especificado
- Busca automáticamente en la carpeta `data/` si no se encuentra en la ruta actual
- Filtra filas con datos faltantes
- Muestra el número total de registros cargados

**Ejemplo de uso:**

```
Ruta del archivo CSV: penguins_size.csv
→ Archivo encontrado en: data/penguins_size.csv
→ Datos cargados: 342
```

### 2️⃣ **Dividir Datos**

- Mezcla aleatoriamente el dataset
- Divide en **80% entrenamiento** y **20% prueba**
- Asegura distribución balanceada

**Ejemplo de salida:**

```
Datos divididos: 273 entrenamiento, 69 prueba.
```

### 3️⃣ **Entrenar Perceptrón**

- Solicita número de **épocas** (iteraciones)
- Solicita **tasa de aprendizaje** (learning rate)
- Muestra evolución de pesos en cada época
- Actualiza pesos usando descenso de gradiente

**Ejemplo interactivo:**

```
Número de épocas: 100
Tasa de aprendizaje: 0.01

Época 1: w1=0.1823, w2=1.8150, b=0.0100
Época 2: w1=0.3512, w2=3.5820, b=0.0200
...
Época 100: w1=2.4567, w2=12.3456, b=0.9800
```

### 4️⃣ **Probar Perceptrón**

- Evalúa el modelo con el conjunto de prueba
- Muestra clasificaciones correctas e incorrectas
- Calcula **precisión total** (accuracy)
- Imprime valor de activación para cada predicción

**Ejemplo de salida:**

```
Correcto Gentoo 1 5.23
Correcto Adelie 0 -2.15
Es NO Gentoo etiquetado Incorrectamente
...
Precisión: 95.65% (66/69 correctos)
```

### 5️⃣ **Validación Cruzada**

- Solicita número de **folds** (k)
- Divide dataset en k subconjuntos
- Entrena y evalúa k veces (cada fold como prueba una vez)
- Calcula **precisión promedio** con desviación estándar

**Ejemplo de salida:**

```
Número de folds: 5

Fold 1: Precisión = 94.12%
Fold 2: Precisión = 96.08%
Fold 3: Precisión = 95.59%
Fold 4: Precisión = 93.75%
Fold 5: Precisión = 97.06%

Precisión promedio: 95.32% (±1.24%)
```

### 6️⃣ **Función de Pérdida (Loss)**

- Calcula el **Error Cuadrático Medio** (MSE)
- Evalúa la diferencia entre predicciones y valores reales
- Indicador de qué tan bien se ajusta el modelo

**Ejemplo de salida:**

```
Función de pérdida (MSE): 0.0234
```

### 7️⃣ **Salir**

- Termina la ejecución del programa

---

## 🛠️ Requisitos del Sistema

### 💾 Software Necesario

<div align="center">

| 🛠️ Requisito                                           | 📦 Versión          | 🎯 Propósito                  |
| :------------------------------------------------------- | :------------------- | :----------------------------- |
| **[.NET SDK](https://dotnet.microsoft.com/download)** | 8.0+                 | Compilación y ejecución      |
| **Sistema Operativo**                              | Windows/Linux/macOS  | Compatibilidad multiplataforma |
| **Editor** *(opcional)*                          | VS / VS Code / Rider | Desarrollo y debugging         |

</div>

### Datos Requeridos

- **Archivo CSV**: `penguins_size.csv` con las siguientes columnas mínimas:
  - `species` (string): Especie del pingüino
  - `culmen_depth_mm` (double): Profundidad del pico
  - `flipper_length_mm` (double): Longitud de la aleta

---

## 🚀 Instalación y Ejecución

<div align="center">

### 📥 Guía de Instalación Rápida

![Git](https://img.shields.io/badge/Git-Required-F05032?style=flat-square&logo=git&logoColor=white)
![.NET](https://img.shields.io/badge/.NET%208.0-Required-512BD4?style=flat-square&logo=dotnet&logoColor=white)

</div>

### 📦 Paso 1: Clonar el Repositorio

```bash
git clone https://github.com/tu-usuario/perceptron-penguins.git
cd perceptron-penguins/rnaperceptron
```

### 🔍 Paso 2: Verificar Instalación de .NET

```bash
dotnet --version
# ✅ Debe mostrar: 8.0.x o superior
```

> 💡 **Tip**: Si no tienes .NET instalado, descárgalo desde: [dotnet.microsoft.com/download](https://dotnet.microsoft.com/download)

### 🔨 Paso 3: Compilar el Proyecto

```bash
dotnet build
```

**Salida esperada:**

```
Microsoft (R) Build Engine version X.X.X
...
Build succeeded.
    0 Warning(s)
    0 Error(s)
```

### Paso 4: Ejecutar el Programa

```bash
dotnet run
```

### Paso 5: Interactuar con el Menú

Sigue las instrucciones en pantalla:

1. **Cargar datos**: Ingresa `penguins_size.csv`
2. **Dividir datos**: Selecciona opción `2`
3. **Entrenar**: Selecciona opción `3` → Épocas: `100` → LR: `0.01`
4. **Probar**: Selecciona opción `4`
5. **Validación cruzada**: Selecciona opción `5` → Folds: `5`

---

## 📊 Estructura del Dataset

<div align="center">

### 🐧 Palmer Penguins Dataset

![Dataset](https://img.shields.io/badge/Dataset-Palmer%20Penguins-00BFFF?style=for-the-badge)
![Samples](https://img.shields.io/badge/Samples-342-green?style=for-the-badge)
![Features](https://img.shields.io/badge/Features-2-orange?style=for-the-badge)
![Classes](https://img.shields.io/badge/Classes-Binary-red?style=for-the-badge)

</div>

El archivo `penguins_size.csv` contiene datos recopilados por la **Palmer Station Antarctica LTER** sobre tres especies de pingüinos en el Archipiélago Palmer.

> 🌍 **Origen**: Estación Palmer, Antártida - Investigación ecológica LTER

#### 📋 Columnas del Dataset

<div align="center">

| 📊 Columna            | 🏷️ Tipo | 📝 Descripción           | 💡 Ejemplo                |   🎯 Uso   |
| :-------------------- | :-------- | :------------------------ | :------------------------ | :--------: |
| `species`           | string    | Especie del pingüino     | Adelie, Gentoo, Chinstrap |   Label   |
| `island`            | string    | Isla de observación      | Torgersen, Biscoe, Dream  |     -     |
| `culmen_length_mm`  | double    | Longitud del pico (mm)    | 39.1, 50.0                |     -     |
| `culmen_depth_mm`   | double    | Profundidad del pico (mm) | 18.7, 15.3                | ⭐ Feature |
| `flipper_length_mm` | double    | Longitud de la aleta (mm) | 181, 220                  | ⭐ Feature |
| `body_mass_g`       | double    | Masa corporal (gramos)    | 3750, 5550                |     -     |
| `sex`               | string    | Sexo del pingüino        | MALE, FEMALE              |     -     |

</div>

> ⭐ **Características seleccionadas**: Solo `culmen_depth_mm` y `flipper_length_mm` se usan para el entrenamiento

### Ejemplo de Filas del CSV

```csv
species,island,culmen_length_mm,culmen_depth_mm,flipper_length_mm,body_mass_g,sex
Adelie,Torgersen,39.1,18.7,181,3750,MALE
Adelie,Torgersen,39.5,17.4,186,3800,FEMALE
Gentoo,Biscoe,46.1,13.2,211,4500,FEMALE
Gentoo,Biscoe,50.0,16.3,230,5700,MALE
Chinstrap,Dream,46.5,17.9,192,3500,FEMALE
```

### Preprocesamiento de Datos

El programa aplica automáticamente:

1. **Filtrado de valores faltantes**: Omite filas con "NA" en columnas críticas
2. **Parseo numérico**: Convierte strings a double con `CultureInfo.InvariantCulture`
3. **Codificación binaria**:
   - Gentoo → **1** (clase positiva)
   - Adelie/Chinstrap → **0** (clase negativa)

---

## 📈 Ejemplo de Flujo Completo

### Ejecución Paso a Paso

```
--- MENÚ PERCEPTRÓN PINGÜINOS ---
1. Cargar datos
2. Dividir datos (80% entrenamiento, 20% prueba)
3. Entrenar perceptrón
4. Probar perceptrón
5. Validación cruzada
6. Mostrar función de pérdida (Loss)
7. Salir
Seleccione una opción: 1

Ruta del archivo CSV: penguins_size.csv
Archivo encontrado en: data/penguins_size.csv
Datos cargados: 342

--- MENÚ PERCEPTRÓN PINGÜINOS ---
...
Seleccione una opción: 2

Datos divididos: 273 entrenamiento, 69 prueba.

--- MENÚ PERCEPTRÓN PINGÜINOS ---
...
Seleccione una opción: 3

Número de épocas: 50
Tasa de aprendizaje: 0.01

Época 1: w1=0.1520, w2=2.1100, b=0.0100
Época 2: w1=0.2984, w2=4.1523, b=0.0200
...
Época 50: w1=1.8945, w2=10.2341, b=0.4823

--- MENÚ PERCEPTRÓN PINGÜINOS ---
...
Seleccione una opción: 4

Correcto Gentoo 1 4.52
Correcto Adelie 0 -1.83
Correcto Gentoo 1 5.21
Correcto Chinstrap 0 -2.14
Es NO Gentoo etiquetado Incorrectamente
...
Precisión: 97.10% (67/69 correctos)

--- MENÚ PERCEPTRÓN PINGÜINOS ---
...
Seleccione una opción: 5

Número de folds: 5
Número de épocas: 50
Tasa de aprendizaje: 0.01

Fold 1: Precisión = 95.59%
Fold 2: Precisión = 97.06%
Fold 3: Precisión = 96.32%
Fold 4: Precisión = 94.85%
Fold 5: Precisión = 98.53%

Precisión promedio: 96.47% (±1.35%)
```

---

## 🧪 Conceptos Clave Implementados

<div align="center">

### 🎓 Fundamentos Teóricos del Proyecto

</div>

<table>
<tr>
<td width="33%">

<table>
<tr>
<td width="50%">

---

## 🎓 Conceptos Avanzados (Opcional)

### Limitaciones del Perceptrón Simple

1. **Solo problemas linealmente separables**: No puede resolver XOR, XNOR
2. **Clasificación binaria únicamente**: Para multiclase se requiere perceptrón multicapa
3. **Sin capacidad de aprendizaje de características**: Las features deben ser significativas

### Extensiones Posibles

- **Perceptrón Multicapa (MLP)**: Múltiples capas con backpropagation
- **Regularización**: Prevenir overfitting
- **Normalización de datos**: Mejorar convergencia
- **Diferentes funciones de activación**: Sigmoide, ReLU, Tanh
- **Optimizadores avanzados**: Adam, RMSprop, Momentum

---

## 🔬 Resultados Esperados

### 📊 Métricas Típicas en Palmer Penguins

<div align="center">

**Configuración Estándar**

![Epochs](https://img.shields.io/badge/Épocas-50--100-blue)
![LR](https://img.shields.io/badge/Learning%20Rate-0.01--0.05-green)
![Accuracy](https://img.shields.io/badge/Accuracy-95--98%25-success)

</div>

| 📈 Métrica                       | 🎯 Valor Típico | 📝 Interpretación                          |
| :-------------------------------- | :--------------- | :------------------------------------------ |
| **Accuracy**                | ~96%             | Porcentaje de clasificaciones correctas     |
| **Loss (MSE)**              | 0.02-0.05        | Error cuadrático medio (más bajo = mejor) |
| **Convergencia**            | 30-50 épocas    | Número de épocas hasta estabilización    |
| **Tiempo de entrenamiento** | < 1 segundo      | Velocidad en dataset completo               |

### Análisis de Errores Comunes

**Clasificaciones incorrectas típicas:**

- Pingüinos Chinstrap con características similares a Gentoo
- Pingüinos Adelie jóvenes con aletas más largas
- Mediciones en los límites de decisión (frontera lineal)

---

## 🐛 Solución de Problemas

### Error: "Archivo no encontrado"

```bash
# Solución 1: Verificar que el archivo esté en data/
ls data/penguins_size.csv

# Solución 2: Proporcionar ruta absoluta
Ruta del archivo CSV: C:\ruta\completa\penguins_size.csv
```

### Error: "Datos cargados: 0"

- **Causa**: Formato CSV incorrecto o todas las filas tienen "NA"
- **Solución**: Verificar que el CSV tenga columnas correctas y datos válidos

### Precisión muy baja (<80%)

- **Causa posible**: Learning rate muy alto
- **Solución**: Reducir α a 0.01 o menos

### No converge (loss aumenta)

- **Causa posible**: Learning rate muy alto
- **Solución**: Reducir α o aumentar épocas

---

## 💻 Tecnologías Utilizadas

<div align="center">

### 🛠️ Stack Tecnológico

![C#](https://img.shields.io/badge/C%23-11.0-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Cross--Platform-orange?style=for-the-badge)

</div>

<table>
<tr>
<td width="50%">

> ⚠️ **Nota Importante**: Este proyecto **NO utiliza librerías de Machine Learning** (sin ML.NET, TensorFlow, etc.). Todo el algoritmo está implementado **manualmente desde cero** para fines educativos y comprensión profunda de los fundamentos.

---

## 📚 Referencias y Recursos

<div align="center">

### 📖 Bibliografía Académica

</div>

### 📄 Papers Fundamentales

<table>
<tr>
<td width="50%">

### Datasets

- **Palmer Penguins Dataset**
  Gorman KB, Williams TD, Fraser WR (2014)
  _"Ecological Sexual Dimorphism and Environmental Variability within a Community of Antarctic Penguins"_
  PLOS ONE 9(3): e90081.
  [https://doi.org/10.1371/journal.pone.0090081](https://doi.org/10.1371/journal.pone.0090081)

### Recursos Adicionales

- [Documentación .NET 8.0](https://learn.microsoft.com/dotnet/)
- [Neural Networks and Deep Learning (Nielsen)](http://neuralnetworksanddeeplearning.com/)
- [Perceptron Wikipedia](https://en.wikipedia.org/wiki/Perceptron)
- [Palmer Penguins Repository](https://github.com/allisonhorst/palmerpenguins)

---

## 🤝 Contribuciones

Este proyecto es de **código abierto** con fines educativos. Se aceptan contribuciones para:

- ✨ **Mejoras de código**: Refactorización, optimización
- 📖 **Documentación**: Comentarios, ejemplos adicionales
- 🐛 **Corrección de bugs**: Reportar o solucionar errores
- 🎨 **Visualizaciones**: Gráficos de fronteras de decisión
- 🧪 **Tests unitarios**: Implementar pruebas automatizadas
- 🌟 **Nuevas características**:
  - Normalización de datos
  - Diferentes funciones de activación
  - Exportación de resultados a CSV
  - Gráficos de convergencia

### Cómo Contribuir

1. Fork el repositorio
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add: descripción del cambio'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

---

## 📝 Licencia

Este proyecto está licenciado bajo la **MIT License**.

```
MIT License

Copyright (c) 2026 Juan Carlos González - Universidad del Sur

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 👨‍🎓 Autor

<div align="center">

<img src="https://img.shields.io/badge/Estudiante-Sistemas%20Inteligentes-blue?style=for-the-badge" alt="Estudiante">
<img src="https://img.shields.io/badge/Universidad-ISU-orange?style=for-the-badge" alt="Universidad">

### **Juan Carlos González**

*Estudiante de Sistemas Inteligentes*
**Universidad del Sur (ISU)**

---

[![Email](https://img.shields.io/badge/Email-tu--email%40example.com-red?style=flat-square&logo=gmail&logoColor=white)](mailto:tu-email@example.com)
[![GitHub](https://img.shields.io/badge/GitHub-tu--usuario-181717?style=flat-square&logo=github)](https://github.com/tu-usuario)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Tu%20Perfil-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/tu-perfil)

</div>

---

## 🙏 Agradecimientos

- **Profesor Rodolfo Esteban Ibarra** - Curso DSIC409 Seminario de Redes Neuronales
- **Universidad del Sur (ISU)** - Infraestructura y recursos académicos
- **Dr. Kristen Gorman** - Recopilación del dataset Palmer Penguins
- **Palmer Station Antarctica LTER** - Datos de investigación ecológica
- **Comunidad .NET** - Documentación y herramientas

---

---

<div align="center">

## 📊 Estadísticas del Proyecto

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-FF6F00?style=for-the-badge&logo=brain&logoColor=white)
![Neural Network](https://img.shields.io/badge/Neural%20Network-Perceptron-blueviolet?style=for-the-badge)

![Lines of Code](https://img.shields.io/badge/Lines%20of%20Code-500+-blue?style=flat-square)
![Files](https://img.shields.io/badge/Files-5-green?style=flat-square)
![Language](https://img.shields.io/badge/Language-C%23-purple?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Cross--Platform-orange?style=flat-square)

---

### ⭐ Si este proyecto te fue útil, considera darle una estrella ⭐

**Hecho con ❤️ para fines educativos**

---

### 📞 ¿Tienes Preguntas?

💬 Abre un [Issue](https://github.com/tu-usuario/perceptron-penguins/issues) | 📧 Envía un [Email](mailto:tu-email@example.com) | 📚 Lee la [Documentación](#-red-neuronal-perceptrón)

---

**© 2026 Juan Carlos González - Universidad del Sur (ISU)**
*Seminario de Redes Neuronales | DSIC409*

[⬆ Volver arriba](#-red-neuronal-perceptrón)

</div>

---
