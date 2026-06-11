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

El modelo recomendado es la **Regresión Lineal**, con monitoreo de MAE en producción para detectar *data drift*. El informe completo está en [`docs/Informe_de_Resultados.md`](docs/Informe_de_Resultados.md).
## Estructura del repositorio

```
prediccion-peso-pollo/
├── README.md                                  # Este archivo
├── requirements.txt                           # Dependencias de Python
├── .gitignore
├── data/
│   └── Data_caso_practico.xlsx                # Dataset (1.000 registros, 11 variables)
├── notebooks/
│   └── Caso_practico_Peso_pollo_Final.ipynb   # Código fuente del análisis completo
├── reports/
│   └── Reporte_set_de_pesos.html              # Reporte de calidad de datos (ydata-profiling)
└── docs/
    └── Informe_de_Resultados.md               # Informe de resultados
```

## Descripción del dataset

1.000 observaciones de lotes de pollos de engorde con las siguientes variables:

| Variable | Descripción |
|---|---|
| `Edad_Dias` | Edad del ave (1–42 días) |
| `Consumo_Alimento_g_dia` | Consumo diario de alimento (g) |
| `Temperatura_C` | Temperatura ambiente (°C) |
| `Humedad_%` | Humedad relativa (%) |
| `Densidad_Aves_m2` | Densidad de aves por m² |
| `Mortalidad_%` | Mortalidad del lote (%) |
| `Sexo` | Macho / Hembra |
| `Linea_Genetica` | Arbor Acres / Ross 308 / Cobb 500 |
| `Peso_Inicial_g` | Peso inicial del ave (g) |
| `Peso_Final_g` | **Variable objetivo** — peso final (g) |

## Requisitos

- Python 3.10 o superior
- Jupyter Notebook / JupyterLab, o Google Colab

  
## Instrucciones de instalación y reproducción

### Opción A: entorno local

```bash
# 1. Clonar el repositorio
git clone https://github.com/<tu-usuario>/prediccion-peso-pollo.git
cd prediccion-peso-pollo

# 2. Crear y activar un entorno virtual
python -m venv venv
source venv/bin/activate        # Linux / macOS
# venv\Scripts\activate         # Windows

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Abrir el notebook
jupyter notebook notebooks/Caso_practico_Peso_pollo_Final.ipynb
```

> **Nota sobre la ruta del dataset:** el notebook carga el archivo con
> `pd.read_excel('Data caso práctico.xlsx')`. Si ejecutas el notebook desde la
> carpeta `notebooks/`, ajusta la ruta a:
> ```python
> df = pd.read_excel('../data/Data_caso_practico.xlsx')
> ```

### Opción B: Google Colab

1. Abrir `notebooks/Caso_practico_Peso_pollo_Final.ipynb` en [Google Colab](https://colab.research.google.com/).
2. Subir el archivo `data/Data_caso_practico.xlsx` al entorno de Colab (panel de archivos, ícono de carpeta).
3. Ajustar la ruta de carga si es necesario y ejecutar todas las celdas (`Entorno de ejecución → Ejecutar todas`).

La ejecución completa genera el reporte de calidad `Reporte set de pesos.html` y reproduce todas las tablas y métricas del informe. Los resultados son reproducibles gracias a la semilla fija (`random_state=42`).

## Metodología (resumen)

1. **Exploración y auditoría de calidad** con `ydata-profiling` (0 nulos, 0 duplicados).
2. **Limpieza:** eliminación de `ID_Lote`, detección de outliers (IQR), winsorización a percentiles 1–99, one-hot encoding de `Sexo` y `Linea_Genetica`.
3. **EDA:** `Edad_Dias` (r = 0,99) y `Consumo_Alimento_g_dia` (r = 0,96) dominan la correlación con el peso final.
4. **Modelado:** 5 modelos (Lineal, Ridge, Random Forest, Gradient Boosting, XGBoost) con división 80/20 y escalado sin fuga de datos.
5. **Tuning** de los modelos de árbol (RandomizedSearchCV y ajuste manual).
6. **Análisis de robustez** sin `Edad_Dias`: los modelos mantienen R² > 0,92 apoyándose en el consumo de alimento.

Ver el detalle completo en [`docs/Informe_de_Resultados.md`](docs/Informe_de_Resultados.md).

## Licencia

Proyecto evaluación técnica — caso práctico de Machine Learning.
