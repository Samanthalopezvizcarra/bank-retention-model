# 🏦 Bank – Customer retention model

Modelo de machine learning para predecir si un cliente abandonará el banco, con el objetivo de ayudar a reducir la pérdida de clientes. El objetivo mínimo del proyecto fue alcanzar un **F1 ≥ 0.59**, optimizando modelos para un dataset con fuerte desbalance de clases.

---

## 📘 Descripción del proyecto
Los clientes de un banco abandonan este de forma constante. Como es más rentable retener a un cliente existente que adquirir uno nuevo, se requiere un modelo predictivo que identifique con anticipación a los usuarios con riesgo de churn.

El proyecto incluye:
- Limpieza y preparación de datos  
- Análisis del desequilibrio de clases  
- Entrenamiento de múltiples modelos  
- Aplicación de técnicas de balanceo  
- Optimización de hiperparámetros y umbrales  
- Evaluación final en test usando **F1** y **AUC-ROC**

---

## 🗂 Dataset
Archivo: `/datasets/Churn.csv`

**Características principales:**
- Datos demográficos: `Geography`, `Gender`, `Age`
- Datos financieros: `CreditScore`, `Balance`, `EstimatedSalary`
- Comportamiento: `Tenure`, `NumOfProducts`, `IsActiveMember`, `HasCrCard`
- **Objetivo:** `Exited` (1 = cliente se va, 0 = se queda)

---

## 🛠️ Proceso realizado
1. 🔧 **Preparación del dataset**  
   - Limpieza, codificación categórica y escalado.
   - División en train, validation y test.

2. ⚖️ **Análisis del desbalance**  
   - La clase "Exited" estaba subrepresentada.
   - Primer modelo sin balanceo → bajo recall y F1.

3. 🧪 **Corrección del desequilibrio (3 enfoques):**
   - **Upsampling**
   - **Class weights**
   - **Optimización del umbral (0.50 → mejor equilibrio)**

4. 🤖 **Entrenamiento de modelos**
   - Random Forest (mejor desempeño)
   - Decision Tree
   - Logistic Regression
   - Se probaron múltiples hiperparámetros.

5. 🏆 **Selección del mejor modelo**
   - **Random Forest**  
     `max_depth=5` · `n_estimators=10`  
   - Mayor F1 en validación.

6. 🧪 **Prueba final en el conjunto de test**

---

## 🏆 Resultados finales (Random Forest)
### 🔬 *Conjunto de validación*
- **F1:** 0.6056  
- **Recall:** 0.6962  
- **Precisión:** 0.5359  
- **ROC AUC:** 0.8405  

### 🔬 *Conjunto de prueba*
- **F1:** 0.5608  
- **Recall:** 0.6596  
- **Precisión:** 0.4878  
- **ROC AUC:** 0.8397  
- **Exactitud:** 0.7815  

---

## 📝 Conclusiones
- El dataset presenta un fuerte desbalance, afectando especialmente el recall del modelo base.  
- Al aplicar **upsampling**, **class weights** y **ajuste de umbral**, el modelo mejoró su capacidad para detectar clientes que abandonan.  
- El **Random Forest** optimizado fue el modelo con mejor equilibrio entre recall y precisión.  
- El **AUC-ROC (~0.84)** demuestra buena capacidad de discriminación entre clases.  
- Aunque la precisión disminuyó, el mayor recall permite identificar mejor a clientes en riesgo, lo cual es el objetivo del negocio.  

---

## 🧰 Tecnologías utilizadas
- Python  
- pandas  
- numpy  
- scikit-learn  
- matplotlib / seaborn