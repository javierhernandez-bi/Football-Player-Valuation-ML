# ⚽ Modelos de Machine Learning para la Valoración de Futbolistas

Este proyecto, desarrollado como mi Trabajo Final de Máster en Data Science (CEUPE, 2025), implementa y compara 4 modelos de Machine Learning para predecir el valor de mercado de los futbolistas en las 5 grandes ligas europeas.

*Este análisis es una evolución de mi Tesis de Grado de Economista (Unimet, 2024), donde exploré el mismo problema desde una perspectiva econométrica.*

---

## 🎯 Objetivo del Proyecto

El objetivo principal era construir un modelo que estimara con alta precisión el valor de mercado (según Transfermarkt), utilizando métricas de rendimiento deportivo (de FBREF) y datos contextuales.

## 🛠️ Stack Tecnológico (Herramientas)

* **Lenguaje:** Python
* **Librerías:** Pandas (para limpieza y feature engineering), Scikit-learn (para el modelado y evaluación).
* **Modelos:** Regresión Lineal, Regresión Lasso, Random Forest, y Gradient Boosting.

## 📊 Metodología y Hallazgos

El proceso incluyó una limpieza de datos exhaustiva, *feature engineering* (creación de `Posicion_gen`, etc.) y un filtrado de jugadores con menos del 20% de minutos jugados.

### 1. Comparativa de Modelos

Los modelos de ensamble no lineales superaron ampliamente a los modelos lineales. **Gradient Boosting fue el modelo ganador**, logrando explicar el 72% de la varianza en el valor del jugador.

![Comparativa de Modelos](images/figura_14_comparativa.png)
*(Gráfico basado en la Fig. 14 del TFM)*

### 2. ¿Qué Variables Impulsan el Valor?

El análisis de "Importancia de Variables" (Feature Importance) de los modelos de ensamble reveló hallazgos consistentes:

1.  🥇 **Éxito Colectivo (`W` - Victorias):** Es el predictor individual más fuerte. Ganar eleva el valor de toda la plantilla.
2.  🥈 **Producción Ofensiva (`goals`):** Es el segundo factor más relevante.
3.  🥉 **Potencial (`age`):** La edad es un factor crítico de depreciación.

![Importancia de Variables](images/figura_15_importancia.png)
*(Gráfico basado en la Fig. 15 del TFM)*

## 🔗 Fuentes de Datos

* Los datos originales fueron obtenidos del repositorio de Kaggle de Stepien (2021).
* El código completo para este análisis se encuentra en el Jupyter Notebook: `[NOMBRE_DE_TU_NOTEBOOK].ipynb`

## 👤 Contacto

* **LinkedIn:** https://www.linkedin.com/in/javierhernandez-bi/
* **Email:** jehernandezcvzla@gmail.com
