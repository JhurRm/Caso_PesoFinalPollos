# Informe de Resultados — Predicción del Peso Final de Pollos de Engorde

**Autor:** Jhurlendy Rocha
**Fecha:** Junio 2026
**Variable objetivo:** `Peso_Final_g` (peso final del ave en gramos)

---

## 1. Metodología

El proyecto sigue un pipeline clásico de Machine Learning supervisado para un problema de **regresión**: predecir el peso final de pollos de engorde a partir de variables productivas, ambientales y genéticas.

Las etapas fueron las siguientes:

1. **Carga y exploración inicial** del dataset (`Data_caso_practico.xlsx`), revisando estructura, tipos de datos y estadísticas descriptivas.
2. **Auditoría automática de calidad** con `ydata-profiling`, que generó un reporte HTML interactivo (`Reporte_set_de_pesos.html`) con distribuciones, correlaciones y alertas.
3. **Limpieza y preparación de datos**: eliminación de variables sin valor predictivo, detección y tratamiento de outliers, codificación de variables categóricas.
4. **Análisis exploratorio (EDA)**: distribución de la variable objetivo, matriz de correlaciones y relaciones bivariadas con los principales predictores.
5. **Modelado**: entrenamiento de una familia diversa de cinco modelos — lineales como línea base (Regresión Lineal, Ridge) y de ensamble basados en árboles (Random Forest, Gradient Boosting, XGBoost).
6. **Evaluación y comparación** con métricas MAE, RMSE y R² sobre un conjunto de prueba independiente.
7. **Ajuste de hiperparámetros (tuning)** de los modelos de árbol.
8. **Análisis de robustez**: re-entrenamiento de los modelos excluyendo la variable dominante (`Edad_Dias`) para medir la dependencia del pipeline frente a cambios en la curva de crecimiento genético.

**Decisiones metodológicas clave para garantizar validez:**

- División entrenamiento/prueba **80/20** con semilla fija (`random_state=42`) para reproducibilidad: 800 registros de entrenamiento y 200 de prueba.
- Escalado con `StandardScaler` aplicado **solo a los modelos lineales**, ajustado únicamente sobre el conjunto de entrenamiento (`fit` en train, `transform` en test) para evitar fuga de información (*data leakage*). Los modelos de árbol son invariantes al escalado.
- Copia del dataset (`df_prep`) antes de cualquier transformación, preservando los datos originales.

## 2. Limpieza de datos

El dataset original contiene **1.000 observaciones y 11 variables** (9 numéricas y 2 categóricas).

**Calidad inicial (reporte de profiling):**

- 0 valores faltantes (0,0 %).
- 0 filas duplicadas (0,0 %).
- Alertas de alta correlación entre `Edad_Dias`, `Consumo_Alimento_g_dia` y `Peso_Final_g` (posible multicolinealidad, relevante solo para los modelos lineales).
- `ID_Lote` con 1.000 valores únicos uniformemente distribuidos.

**Acciones de limpieza realizadas:**

1. **Eliminación de `ID_Lote`**: identificador único sin capacidad predictiva.
2. **Detección de outliers** mediante boxplots y el método del rango intercuartílico (IQR, factor 1,5). Solo `Mortalidad_%` presentó outliers: **6 registros**. El resto de variables numéricas no mostró valores atípicos por este criterio.
3. **Registros con `Mortalidad_% = 0`**: se identificaron 16 registros (1,6 %) con mortalidad cero, biológicamente improbable en un ciclo completo de engorde. Al no contar con documentación adicional que confirmara un error de captura, **se conservaron** en el dataset y la decisión quedó documentada.
4. **Tratamiento de outliers por capping (winsorización)**: todas las variables numéricas fueron recortadas a los percentiles 1 y 99, preservando los 1.000 registros sin eliminar datos.
5. **Codificación de variables categóricas** mediante one-hot encoding con `drop_first=True` para evitar multicolinealidad perfecta:
   - `Sexo` (Macho/Hembra) → `Sexo_Macho`
   - `Linea_Genetica` (Arbor Acres, Ross 308, Cobb 500) → `Linea_Genetica_Cobb 500`, `Linea_Genetica_Ross 308`

## 3. Análisis exploratorio

**Variables del dataset:**

| Variable | Tipo | Rango / Categorías | Media |
|---|---|---|---|
| `Edad_Dias` | Numérica | 1 – 42 días | 21,4 |
| `Consumo_Alimento_g_dia` | Numérica | 20 – 231,1 g/día | 122,0 |
| `Temperatura_C` | Numérica | 20 – 34 °C | 27,0 |
| `Humedad_%` | Numérica | 45 – 85 % | 64,7 |
| `Densidad_Aves_m2` | Numérica | 8 – 18 aves/m² | 12,9 |
| `Mortalidad_%` | Numérica | 0 – 6,48 % | 2,55 |
| `Peso_Inicial_g` | Numérica | 38 – 48 g | 43,1 |
| `Sexo` | Categórica | Hembra (511), Macho (489) | — |
| `Linea_Genetica` | Categórica | Arbor Acres (339), Ross 308 (332), Cobb 500 (329) | — |
| `Peso_Final_g` (objetivo) | Numérica | 135 – 3.596,3 g | 1.847,6 |

**Correlación de cada variable con `Peso_Final_g`:**

| Variable | Correlación |
|---|---|
| `Edad_Dias` | **0,990** |
| `Consumo_Alimento_g_dia` | **0,965** |
| `Peso_Inicial_g` | 0,026 |
| `Densidad_Aves_m2` | 0,019 |
| `Humedad_%` | −0,005 |
| `Temperatura_C` | −0,006 |
| `Mortalidad_%` | −0,057 |

**Hallazgos principales:**

- La variable objetivo presenta un rango amplio (135 – 3.596 g) explicado por la edad de las aves: el dataset incluye registros a lo largo de todo el ciclo de engorde (1 a 42 días), por lo que el peso final a 7 días es naturalmente menor que a 42 días.
- `Edad_Dias` (r = 0,99) y `Consumo_Alimento_g_dia` (r = 0,96) **dominan la relación lineal** con el peso final. El diagrama de dispersión Edad vs. Peso confirma una relación lineal fuerte.
- Las variables ambientales y de manejo (temperatura, humedad, densidad) tienen correlación lineal prácticamente nula, aunque podrían aportar en modelos no lineales.
- Los boxplots por categoría muestran que los **machos tienden a mayor peso** en condiciones equivalentes, y que las tres líneas genéticas presentan distribuciones de peso comparables.
- Dado el panorama de correlaciones, **no se generaron variables derivadas** (feature engineering adicional).

## 4. Selección de variables

A partir de la limpieza y el EDA, el conjunto final de predictores quedó conformado por **10 variables**:

```
Edad_Dias, Consumo_Alimento_g_dia, Temperatura_C, Humedad_%,
Densidad_Aves_m2, Mortalidad_%, Peso_Inicial_g,
Sexo_Macho, Linea_Genetica_Cobb 500, Linea_Genetica_Ross 308
```

Criterios aplicados:

- **Exclusión de `ID_Lote`** por ser identificador sin información predictiva.
- **Conservación de todas las variables restantes**, incluidas las de baja correlación lineal, ya que los modelos de árbol pueden capturar relaciones no lineales e interacciones.
- **Conciencia de la multicolinealidad** entre `Edad_Dias` y `Consumo_Alimento_g_dia`: se manejó mediante regularización (Ridge) en el frente lineal y mediante la invariancia natural de los modelos de árbol.
- Como prueba de robustez se evaluó adicionalmente un escenario **sin `Edad_Dias`** (sección 6), para medir cuánto dependen los modelos del predictor dominante.

## 5. Modelos evaluados

Se entrenaron cinco modelos sobre la misma partición 80/20:

| # | Modelo | Configuración | Justificación |
|---|---|---|---|
| 1 | Regresión Lineal | Por defecto, datos escalados | Línea base interpretable |
| 2 | Ridge | α = 1, datos escalados | Regularización L2 para mitigar colinealidad |
| 3 | Random Forest | 300 árboles | No requiere escalado, robusto a outliers, importancia de variables nativa |
| 4 | Gradient Boosting | Parámetros por defecto | Ensamble secuencial que corrige errores iterativamente |
| 5 | XGBoost | 300 estimadores, learning_rate = 0,05, max_depth = 4 | Boosting optimizado con regularización L1+L2 integrada |

**Métricas de evaluación:** MAE (error medio en gramos, directamente interpretable en producción), RMSE (penaliza errores grandes) y R² (proporción de varianza explicada).

### Resultados en el conjunto de prueba (con todas las variables)

| Modelo | MAE (g) | RMSE (g) | R² |
|---|---|---|---|
| **Regresión Lineal** | **70,23** | **88,43** | **0,9910** |
| Ridge | 70,60 | 88,72 | 0,9910 |
| Gradient Boosting | 71,88 | 89,89 | 0,9907 |
| XGBoost | 72,41 | 91,63 | 0,9903 |
| Random Forest | 83,29 | 104,11 | 0,9875 |

### Ajuste de hiperparámetros

| Modelo afinado | Método | MAE (g) | RMSE (g) | R² |
|---|---|---|---|---|
| Random Forest | RandomizedSearchCV (10 iter., CV=3) | 83,44 | 104,22 | 0,9875 |
| Gradient Boosting | 1000 est., lr = 0,01, depth = 3, subsample = 0,8 | 70,73 | 89,22 | 0,9908 |
| XGBoost | 500 est., lr = 0,03, depth = 4, subsample = 0,9 | 72,08 | 90,55 | 0,9906 |

El tuning produjo mejoras marginales en los modelos de boosting, pero **ninguno superó a la regresión lineal simple**. Esto es consistente con la naturaleza del problema: al existir una relación casi perfectamente lineal entre edad y peso (r = 0,99), un modelo lineal captura prácticamente toda la señal disponible.

## 6. Análisis de robustez: modelos sin `Edad_Dias`

**Hipótesis:** la dependencia casi total de `Edad_Dias` hace frágiles a los modelos ante mejoras genéticas que alteren la curva de crecimiento. Si una nueva línea genética crece más rápido, un modelo lineal entrenado con la curva edad-peso histórica predecirá mal hasta que sea reentrenado.

| Modelo | MAE con Edad (g) | MAE sin Edad (g) | RMSE con Edad (g) | RMSE sin Edad (g) | R² sin Edad |
|---|---|---|---|---|---|
| Regresión Lineal | 70,23 | 195,44 | 88,43 | 246,84 | 0,9300 |
| Random Forest | 83,29 | 201,29 | 104,11 | 257,74 | 0,9236 |
| XGBoost | 72,41 | 201,85 | 91,63 | 255,96 | 0,9247 |

Al eliminar `Edad_Dias`, el error se multiplica por ~2,8 en todos los modelos, pero el desempeño sigue siendo competitivo (R² > 0,92) gracias a que `Consumo_Alimento_g_dia` actúa como proxy de la edad. Esto confirma que el pipeline no colapsa ante la ausencia del predictor dominante, aunque la pérdida de precisión es significativa.

## 7. Resultados y conclusiones

1. **`Edad_Dias` es el predictor dominante** del peso final (correlación 0,99), seguido de `Consumo_Alimento_g_dia` (0,96). Las variables ambientales y de manejo aportan poco a la predicción en este dataset.
2. **El mejor modelo es la Regresión Lineal**: MAE de 70,23 g, RMSE de 88,43 g y R² de 0,9910 en el conjunto de prueba. Ridge obtiene resultados prácticamente idénticos.
3. **Los modelos de árbol no aportan ventaja predictiva** en este problema, ni siquiera tras el ajuste de hiperparámetros, porque la relación subyacente es esencialmente lineal. Gradient Boosting afinado (MAE 70,73 g) queda apenas por detrás del modelo lineal.
4. **Sin `Edad_Dias`, los modelos mantienen un desempeño aceptable** (R² ≈ 0,92 – 0,93) apoyándose en el consumo de alimento, lo que da un margen de robustez operativa.
5. **Limitación clave:** los modelos lineales aprenden una curva edad-peso fija; ante mejoras genéticas que aceleren el crecimiento, las predicciones se degradarán hasta el reentrenamiento.

**Recomendación operativa:** desplegar el **modelo de Regresión Lineal** por su precisión, simplicidad e interpretabilidad, acompañado de un **monitoreo continuo del MAE en producción** para detectar *data drift* (por ejemplo, cambios en la curva de crecimiento por nuevas líneas genéticas) y disparar el reentrenamiento cuando el error supere un umbral definido. Se sugiere además monitorear en paralelo el desempeño de los demás modelos con datos futuros.

---

*Las cifras de este informe provienen directamente de las salidas del notebook `Caso_practico_Peso_pollo_Final.ipynb` y del reporte de calidad `Reporte_set_de_pesos.html` (ydata-profiling v4.18.4).*
