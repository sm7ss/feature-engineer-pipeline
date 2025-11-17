# 🚀 Feature Engineering Pipeline

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Polars](https://img.shields.io/badge/Polars-Fast__DataFrames-red.svg)
![Dask](https://img.shields.io/badge/Dask-Parallel__Computing-orange.svg)
![Prefect](https://img.shields.io/badge/Prefect-Workflow__Orchestration-brightgreen.svg)
![Pydantic](https://img.shields.io/badge/Pydantic-Data__Validation-yellow.svg)

Un sistema avanzado de feature engineering con arquitectura modular, validación de datos y procesamiento distribuido. Diseñado para transformar datos crudos en features listas para machine learning de manera escalable y robusta.

## 📚 Lo que Aprendí en Este Proyecto

### 🏗️ Arquitectura de Software
- **Diseño de pipelines modulares y mantenibles**
- **Patrón de orquestación** con Prefect para workflow management
- **Separación de responsabilidades** entre extracción, transformación y validación

### 🔧 Ingeniería de Datos Avanzada
- **Feature Engineering**: Rolling windows, escalado de features, agregaciones
- **Procesamiento Distribuido**: Uso de Dask para paralelización eficiente
- **Lazy Evaluation**: Implementación con Polars LazyFrame para optimización
- **Join Strategies**: Múltiples estrategias de unión de datasets

### 🛡️ Calidad y Robustez
- **Validación de datos** con Pydantic y modelos estrictos
- **Sistema completo** de manejo de errores y edge cases
- **Configuración centralizada** con archivos TOML
- **Logging estructurado** para monitoreo

### ⚡ Tecnologías Modernas
- **Polars**: Para procesamiento ultra-rápido de datos
- **Dask**: Para escalar horizontalmente las operaciones
- **Prefect**: Para orquestación y scheduling de pipelines
- **Pydantic**: Para validación y settings management

## 🚀 Características Principales

### 📊 Feature Engineering Avanzado
- **Rolling Statistics**: Medias móviles, sumas, min/max con ventanas personalizables
- **Feature Scaling**: Normalización Min-Max y Standardization (Z-score)
- **Agregaciones**: Operaciones de sumarización por grupos
- **Window Functions**: Operaciones temporales con lags personalizables

### 🔄 Pipeline Orchestration
- **Flujos Modulares**: Cada etapa es independiente y testeable
- **Retry Mechanisms**: Reintentos automáticos en fallos
- **Parallel Execution**: Procesamiento distribuido con Dask
- **Memory Management**: Límites de memoria configurables

### 🛡️ Data Validation
- **Schema Validation**: Validación estricta con Pydantic
- **Error Handling**: Manejo comprehensivo de errores
- **Edge Cases**: Detección y manejo de casos límite
- **Type Safety**: Tipado estático con type hints

## 📦 Instalación

```bash
# Clonar el repositorio
git clone https://github.com/sm7ss/feature-engineer-pipeline.git
cd feature-engineer-pipeline

# Instalar dependencias
pip install -r requirements.txt
```

### Dependencias Principales

polars>=0.19.0
dask>=2023.0.0
prefect>=2.0.0
pydantic>=2.0.0
tomli>=2.0.0

## 💻 Uso Rápido

### 1. Configuración

Modifique la estructura del toml existente:

```toml
# config.toml
[data_input_output]
input_path = "datos.csv"
output_path = "features.parquet"

[compute]
use_dask = true
memory_limit = "4GB"
```

### 2. Ejecución del Pipeline

```python
from Pipeline import PipelineOrquestador

# Inicializar pipeline
pipeline = PipelineOrquestador("config.toml")

# Ejecutar feature engineering
pipeline.pipeline_general(estrategia="rolling_data")
```

### 3. Ejemplos de Features Generadas

```python
# Rolling features
df.with_columns([
    pl.col("user_id").rolling_mean(window_size=7).alias("rolling_mean_7d"),
    pl.col("sales").rolling_sum(window_size=30).alias("rolling_sum_30d")
])

# Scaled features
df.with_columns([
    ((pl.col("age") - pl.col("age").min()) / 
     (pl.col("age").max() - pl.col("age").min())).alias("age_minmax")
])
```

## 🎯 Casos de Uso

### 📈 Análisis de Series Temporales

- Features rolling para forecasting
- Lag features para modelos predictivos
- Agregaciones temporales

### 🏪 E-commerce

- Features de comportamiento de usuarios
- Agregaciones de ventas por categorías
- Customer segmentation features

### 🏥 Health Analytics

- Features móviles de signos vitales
- Agregaciones de pacientes
- Normalización de datos médicos

## 🤝 Contribución

¡Las contribuciones son bienvenidas! Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (git checkout -b feature/AmazingFeature)
3. Commit tus cambios (git commit -m 'Add some AmazingFeature')
4. Push a la rama (git push origin feature/AmazingFeature)
5. Abre un Pull Request

## 🏆 Habilidades Demostradas

- Arquitectura de Software: Diseño de sistemas escalables
- Data Engineering: Pipelines ETL/ELT profesionales
- MLOps: Feature engineering para producción
- Code Quality: Buenas prácticas y testing
- DevOps: Configuración y deployment
