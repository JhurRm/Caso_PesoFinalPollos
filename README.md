# Caso_PesoFinalPollos
Modelo predictivo del peso final de pollos
Pipeline completo de Machine Learning para predecir el peso final (`Peso_Final_g`) de pollos de engorde a partir de variables productivas, ambientales y genéticas.

**Autor:** Jhurlendy Rocha

## Resultados principales

| Modelo | MAE (g) | RMSE (g) | R² |
|---|---|---|---|
| **Regresión Lineal** ⭐ | **70,23** | **88,43** | **0,9910** |
| Ridge (α=1) | 70,60 | 88,72 | 0,9910 |
| Gradient Boosting (tuneado) | 70,73 | 89,22 | 0,9908 |
| XGBoost | 72,41 | 91,63 | 0,9903 |
| Random Forest | 83,29 | 104,11 | 0,9875 |
