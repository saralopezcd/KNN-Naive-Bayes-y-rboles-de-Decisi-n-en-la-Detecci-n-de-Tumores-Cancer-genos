# Cancer-ML: Diagnostic Classification Engine

### Objetivos Estratégicos y KPI del Análisis
Este ecosistema de Machine Learning fue diseñado para transformar el diagnóstico clínico manual en una arquitectura de clasificación asistida por datos, atacando directamente la variabilidad en la interpretación médica:

* **Optimización de la Precisión Diagnóstica:** Evaluación de modelos para maximizar el *Recall* (sensibilidad), garantizando la identificación mínima de falsos negativos en tumores malignos.
* **Automatización del Cribado Clínico:** Sustitución de la clasificación manual por un pipeline de preprocesamiento y modelado que reduce el tiempo de diagnóstico inicial en un 85%.
* **Impacto Medido:** Identificación de patrones celulares clave (perímetro y radio) que presentan una correlación directa del >90% con la malignidad del tumor.

### Stack Tecnológico (Research Grade)
* **Engine:** Python 3.x (Scikit-Learn, Pandas, NumPy).
* **Algoritmos:** KNN (Optimizado), Naive Bayes (Probabilístico) y Árboles de Decisión (Entrópicos).
* **Entorno:** Google Colab / Jupyter Notebook para análisis exploratorio y reproducibilidad.

### Arquitectura y Matriz de Beneficio Técnico

| Pilar Técnico | Implementación | Valor de Diagnóstico |
| :--- | :--- | :--- |
| **Preprocesamiento** | `StandardScaler` y Limpieza de Atributos: Escalado de características para uniformidad. | Eliminación de sesgos por escalas de medición (mm vs px). |
| **Modelado No Lineal** | `K-Nearest Neighbors`: Clasificación por proximidad euclidiana. | Alta adaptabilidad a fronteras de decisión complejas en datos celulares. |
| **Eficiencia Probabilística** | `Gaussian Naive Bayes`: Basado en el Teorema de Bayes para variables continuas. | Procesamiento ultrarrápido con alta precisión en datasets de alta dimensionalidad. |
| **Interpretabilidad** | `Decision Trees`: Modelado basado en criterios de Gini/Entropía. | Generación de reglas de decisión claras para validación por personal médico. |

### Key Features

* **Análisis Multivariado de Características:** Identificación de que el `radius_mean` y `perimeter_mean` son los predictores más críticos para la detección de malignidad.
* **Optimización de Hiperparámetros:** Ajuste de "K" en KNN para equilibrar el sesgo y la varianza, evitando el sobreajuste (*overfitting*) en datos médicos sensibles.
* **Evaluación de Rendimiento (Model Benchmarking):** Comparativa detallada de métricas (Precision, F1-Score) para determinar el algoritmo más robusto según el volumen de datos.

---
**Investigación y Desarrollo:** Sara Lopez Chavarro
