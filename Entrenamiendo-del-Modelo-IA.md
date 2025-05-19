# 🤖 Entrenamiento del Modelo IA

La predicción de precios se realiza con un modelo de **Regresión Lineal Múltiple (MLR)** entrenado sobre datos históricos.

---

## 📊 Datos utilizados

- Datos recolectados manualmente de mercados locales
- Barridos (Sweeps) automatizados de portales web (Olimpica, Jumbo, Éxito)
- Datos DANE (Inflación, IPC, etc.)

---

## 🛠️ Algoritmos y librerías

- **scikit-learn**: entrenamiento del modelo
- **xgboost**: pruebas comparativas
- **pandas/numpy**: manejo y procesamiento de datos

---

## 📈 Flujo de entrenamiento

```text
Excel / Web scraping
     ↓
Preprocesamiento con pandas
     ↓
Entrenamiento (MLR)
     ↓
Modelo serializado (pickle)
