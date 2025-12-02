# Wine Quality & Type Classification – Machine Learning Project

Este proyecto aplica técnicas de **clasificación supervisada** para predecir dos objetivos distintos a partir de características fisicoquímicas de vinos (acidez, densidad, sulfatos, azúcar residual, etc.):

- **Predicción del tipo de vino** (tinto vs. blanco) → *clasificación binaria*  
- **Predicción de la calidad del vino** → *clasificación multiclase*

Incluye análisis exploratorio de datos, preprocesamiento, entrenamiento de modelos, evaluación mediante matrices de confusión y comparación de rendimientos.

---

## 🧪 Técnicas aplicadas

### 🔧 Preprocesamiento y análisis de datos
- Limpieza y tratamiento de valores faltantes  
- Imputación y transformación de variables  
- Análisis exploratorio (EDA)  
- Visualizaciones con Matplotlib / Seaborn  
- Selección de características  

### 🤖 Modelado supervisado
Entrenamiento y comparación de varios algoritmos:

- Árboles de Decisión  
- Random Forest  
- K-Nearest Neighbors (KNN)  
- Support Vector Machines (SVM)

Cada modelo se entrena con distintas configuraciones y se selecciona la mejor según su rendimiento.

### 📊 Evaluación
- Matrices de confusión  
- Métricas de precisión, recall y exactitud  
- Comparación de modelos  
- Análisis de errores y clases problemáticas  
- Evaluación de importancia de variables

---

## 📝 Dataset

Se utiliza el dataset **wines.csv**, que contiene variables fisicoquímicas junto con:
- Tipo de vino (tinto / blanco)  
- Puntuación de calidad en escala ordinal  

*El dataset no se incluye en este repositorio.*

---

## 🚀 Objetivo del proyecto

Construir modelos capaces de:

1. Predecir correctamente el **tipo de vino**  
2. Estimar la **calidad del vino** a partir de sus características químicas  
3. Comparar modelos y elegir el más adecuado para cada tarea  
4. Analizar qué variables influyen más en la clasificación

---

## 🛠️ Tecnologías utilizadas

- Python  
- Jupyter Notebook  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib / Seaborn  

---

## 👥 Créditos

Proyecto desarrollado en colaboración con:

- **Mario Martínez Lozano**  
- **Vittorio Perillo**  
- **José Alejandro Viveros Rotonda**

---