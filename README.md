# Lab1_Regresion_lineal

# Laboratorio 1 ML— Análisis y Predicción de Calidad del Aire / Air Quality Analysis and Prediction

## Descripción / Description

Este proyecto explora el conjunto de datos **Air Quality Dataset** del repositorio de la **UCI Machine Learning Repository**, con el objetivo de **analizar la relación entre variables atmosféricas** y construir un **modelo de regresión** para predecir el nivel de monóxido de carbono (CO).

This project explores the **Air Quality Dataset** from the **UCI Machine Learning Repository**) aiming to **analyze the relationship between atmospheric variables** and build a **regression model** to predict carbon monoxide (CO) levels.

---

## Objetivos / Objectives

- Analizar las correlaciones entre variables ambientales.
- Preprocesar los datos (limpieza, imputación de valores faltantes, normalización).
- Entrenar y evaluar modelos de regresión.
- Comparar el rendimiento de diferentes algoritmos mediante métricas estadísticas.

---

## Resultados del Modelo 1 / Model Results

| Métrica / Metric | Valor / Value |
|------------------|---------------|
| **RMSE** | 0.702 |
| **R²** | 0.497 |
| **MAE** | 0.460 |
| **MSE** | 0.493 |

📈 **Interpretación:**  
El modelo logra una predicción razonable del nivel de CO(GT), aunque con un margen de error moderado.  
El valor de R² ≈ 0.5 indica que el modelo explica cerca del 50% de la variabilidad de los datos, lo cual es aceptable para un problema ambiental con alta variabilidad externa.

---

## Librerías utilizadas / Used Libraries

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `IPython.display` (para Markdown y visualización en Colab)

---

## Ejecución del proyecto / How to Run the Project

### Opción 1: Ejecutar en Google Colab / Run on Google Colab

1. Sube el archivo **`Laboratorio_1.ipynb`** a tu Google Drive.  
2. Ábrelo con **Google Colab**.  
3. Asegúrate de tener las librerías necesarias ejecutando:
   
   !pip install pandas numpy matplotlib seaborn scikit-learn

Nota: Documento elaborado con ayuda de IA basado en note book de trabajo y ajustado a la necesidad.
