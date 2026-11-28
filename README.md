# FINAL-PREDICTIVO

Examen final de Análisis Predictivo (ITBA). Se estima el **límite de crédito registrado** (`Credit_Limit`) de clientes que ya tienen tarjeta, con el dataset BankChurners.

El modelo genera un **límite de referencia** que ayuda a revisar casos atípicos y a explicar cómo se llegó a ese monto. Con esta base no se puede reconstruir la decisión original del banco ni recomendar un límite óptimo, y el dataset no registra historial de pagos ni mora.

## Resultado

| Modelo | MAE validación (5 folds, dev) | MAE test |
|---|---|---|
| **HistGradientBoosting (modelo final)** | 4.939,3 | **4.967,62 USD** |
| Árbol de decisión de profundidad 3 (explicable) | 4.996,0 | 5.004,9 |
| Baseline: mediana por rango de ingresos | 4.999,4 | 4.996,8 |
| Baseline: mediana global | 6.019,4 | 5.974,4 |

Las métricas de validación se usaron para seleccionar el modelo. El test (`data/test.csv`, 2.026 clientes) se usó una sola vez para evaluar la configuración ya fijada.

## Instalación

Requiere **Python 3.14**: el proyecto se generó y verificó con Python 3.14.3. Todos los comandos se ejecutan desde la carpeta raíz del repositorio, porque las notebooks usan rutas relativas.

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

`requirements.txt` fija las versiones exactas (entre ellas **scikit-learn 1.9.1**). El archivo `artifacts/modelo_final.joblib` solo se carga de forma confiable con esa misma versión de scikit-learn.

## Reproducir la entrega: notebooks 05 y 06

Ejecutar **en este orden**:

1. **`05_entrenamiento_final.ipynb`**: entrena el pipeline completo (preprocesamiento + HistGradientBoosting) con todo `data/dev.csv`, usando la configuración de `artifacts/02_best_candidate.json`, y lo guarda en `artifacts/modelo_final.joblib`.
2. **`06_evaluacion_final.ipynb`**: carga `artifacts/modelo_final.joblib` sin reentrenar, lo aplica a `data/test.csv` y calcula el MAE.

Desde la terminal, cada una en un kernel nuevo:

```bash
jupyter nbconvert --to notebook --execute --inplace 05_entrenamiento_final.ipynb
jupyter nbconvert --to notebook --execute --inplace 06_evaluacion_final.ipynb
```

También se pueden abrir y ejecutar con *Run All* en Jupyter o VS Code, seleccionando el kernel del entorno `.venv`.

**Resultado esperado:** la notebook 06 evalúa **2.026 clientes** y obtiene un **MAE de 4.967,62 USD**. Si el MAE redondeado a un decimal no da 4.967,6, la notebook se detiene con un error.

La notebook 06 también funciona sola, porque el modelo ya entrenado está incluido en `artifacts/`. Si la versión de scikit-learn instalada es otra, conviene ejecutar primero la 05 para regenerar el modelo: el entrenamiento es determinístico y debe dar el mismo MAE.

## Estructura

```
├── 01_eda.ipynb                        Análisis exploratorio, partición dev/test, fuga y selección de variables
├── 02_modelado_avanzado.ipynb          Comparación de modelos con validación cruzada y ajuste de hiperparámetros
├── 03_evaluacion_modelo_avanzado.ipynb Evaluación única del modelo elegido en test
├── 04_modelo_simplificado.ipynb        Árbol explicable (profundidad ≤ 3) y comparación con el modelo avanzado
├── 05_entrenamiento_final.ipynb        Entrega: entrena y guarda el modelo final
├── 06_evaluacion_final.ipynb           Entrega: carga el modelo y lo evalúa en test
├── requirements.txt
├── data/
│   ├── BankChurners.csv                Dataset original
│   ├── dev.csv                         80 % desarrollo (generado por 01, semilla 42)
│   ├── test.csv                        20 % test reservado (generado por 01, semilla 42)
│   └── feature_sets.json               Variables principales, condicionales y excluidas
└── artifacts/
    ├── 02_best_candidate.json          Configuración del modelo final (preprocesamiento + hiperparámetros)
    ├── modelo_final.joblib             Pipeline entrenado (generado por 05)
    └── 0X_*.json / 0X_*.csv            Métricas y predicciones de las notebooks 02–04
```

Las notebooks 01 a 04 documentan el análisis completo y no hace falta ejecutarlas para reproducir la entrega. Si se vuelve a ejecutar la 01, regenera `dev.csv` y `test.csv` con la misma semilla, así que la partición no cambia.

## Datos

BankChurners (Kaggle): 10.127 clientes de tarjeta de crédito. Las variables del modelo final son `Income_Category`, `Total_Relationship_Count`, `Months_on_book`, `Customer_Age` y `Dependent_count`. Las exclusiones y su motivo (fuga de información, atributos sensibles, variables de uso posteriores al límite) están en `01_eda.ipynb` y `data/feature_sets.json`.
