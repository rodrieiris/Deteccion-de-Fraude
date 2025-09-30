# Detección de Fraude en Transacciones

## Descripción general

Este proyecto implementa un sistema de **detección de fraude en transacciones financieras** utilizando técnicas de *Machine Learning* y métodos explicativos (*Explainable AI*).  
El objetivo es clasificar transacciones como **fraudulentas** o **legítimas**, y además aportar interpretabilidad sobre las decisiones del modelo.

**Resumen del proyecto:**
- **Problema**: identificar transacciones fraudulentas en un dataset altamente desbalanceado.  
- **Enfoque**: comparación de diferentes modelos (Random Forest, XGBoost, Isolation Forest, Autoencoders).  
- **Valor añadido**: aplicación de técnicas de interpretabilidad (SHAP, LIME) para comprender por qué el modelo toma una decisión.

---

## Dataset

El dataset utilizado proviene de **Kaggle**:  
[Credit Card Fraud Detection Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

- Contiene **284.807 transacciones**, de las cuales **492 son fraudulentas** (~0.17%).  
- Incluye variables transformadas mediante **PCA** para proteger la confidencialidad.  
- La clase objetivo es **Class** (`0 = legítima`, `1 = fraude`).  

⚠️ Debido a su tamaño, el dataset **no está incluido en este repositorio**.  
Descárgalo desde Kaggle y colócalo en una carpeta como `creditcard.csv`.

---

## Metodología
1. Exploración y análisis de datos (EDA)
  - Análisis de la distribución de variables.
  - Visualización de la clase objetivo (altamente desbalanceada).
  - Correlación entre variables.

2. Preprocesamiento
  - Escalado y normalización de variables.
  - Tratamiento del desbalanceo con SMOTE y undersampling.
  - División en conjuntos de entrenamiento, validación y prueba.

3. Modelado
  - Modelos aplicados y comparados:
  - Random Forest
  - XGBoost
  - Isolation Forest (detección de anomalías).
  - Autoencoders (detección no supervisada).

4. Evaluación
  - Métricas utilizadas:
  - Precisión (Accuracy)
  - Recall (Sensibilidad) → métrica crítica en fraude.
  - F1-score
  - AUC-ROC

5. Interpretabilidad
  - SHAP → importancia global de variables.
  - LIME → explicación de predicciones individuales.

## Resultados esperados
1. Comparación entre modelos con métricas clave.
2. Curvas ROC y matrices de confusión.
3. Visualización de importancia de variables con SHAP.
4. Ejemplos de explicaciones individuales con LIME.

### Ejemplo de interpretación con SHAP:
La variable V14 presenta una contribución positiva a la predicción de fraude, mientras que V2 tiende a reducir la probabilidad de fraude.

## Mejoras futuras
1. Modularizar el código en scripts (src/).
2. Implementar una API REST con FastAPI/Flask para servir el modelo.
3. Crear una demo interactiva en Streamlit para probar predicciones en tiempo real.
4. Optimización de hiperparámetros con GridSearch/Optuna.
5. Implementación en sistemas de streaming con Kafka.

## Tecnologías y librerías utilizadas
1. Lenguaje: Python
2. Procesamiento de datos: Pandas, NumPy
3. Machine Learning: scikit-learn, XGBoost
4. Interpretabilidad: SHAP, LIME
5. Visualización: Matplotlib, Seaborn
6. Opcional: TensorFlow, PyTorch
