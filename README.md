# Análisis Multivariado: Estilo de Vida Saludable y Sueño

Proyecto de la experiencia educativa **Métodos Multivariados** (Ingeniería en Ciencia de Datos — Universidad Veracruzana), enfocado en identificar patrones latentes entre hábitos diarios, indicadores cardiovasculares y trastornos del sueño.

## Integrantes y Docente
* **Autores:** Jesús Eduardo Conde Flores y Max Salazar

## Contenido del Repositorio
* `multivariateproject.ipynb`: Notebook en Python con limpieza de datos, estandarización, Análisis de Componentes Principales (PCA) y Análisis Factorial Exploratorio (AFE).
* `Sleep_health_and_lifestyle_dataset.csv`: Base de datos utilizada (374 registros).

## Resumen de Resultados

### 1. Análisis de Componentes Principales (PCA)
Con variables estandarizadas (`StandardScaler`) y bajo el criterio de Kaiser ($\lambda > 1$), se retuvieron **dos componentes principales** que explican el **70.98%** de la varianza total:
* **PC1 ($\lambda = 1.8979$ — 37.86%):** Asociado principalmente con los niveles de actividad física (`Physical Activity` y `Daily Steps`).
* **PC2 ($\lambda = 1.6608$ — 33.13%):** Contrasta la duración del sueño y la edad frente a la frecuencia cardíaca en reposo.
* **Patrones por trastorno (`Sleep Disorder`):** Los casos sin trastorno (`None`) se agrupan hacia mayor duración de sueño y menor frecuencia cardíaca; `Insomnia` tiende a menor descanso y menor actividad; `Sleep Apnea` presenta mayor dispersión hacia niveles altos de actividad y frecuencia cardíaca.

### 2. Análisis Factorial Exploratorio (AFE — Rotación Varimax)
* **Pruebas de adecuación:** Esfericidad de Bartlett significativa ($\chi^2 = 717.24$, $gl = 10$, $p = 1.25 \times 10^{-147}$) e índice KMO global de $0.3142$.
* **Factor 1 — Actividad Física:** Agrupa `Physical Activity` ($0.954$) y `Daily Steps` ($0.920$).
* **Factor 2 — Descanso y Perfil Cardiovascular:** Agrupa `Sleep Duration` ($-0.851$), `Heart Rate` ($0.791$) y `Age` ($-0.623$).

## Herramientas Utilizadas
* **Lenguaje:** Python 3 (Google Colab)
* **Librerías:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`
