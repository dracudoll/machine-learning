# Machine Learning

Portafolio de proyectos académicos de Machine Learning realizados entre 2024 y 2025, enfocados en análisis exploratorio de datos, preprocesamiento, aprendizaje supervisado y no supervisado mediante Python y Jupyter Notebook.

## Proyectos

| Proyecto | Descripción | Año |
| --- | --- | --- |
| [Counter-Strike — Análisis predictivo](./counter-strike/) | Predicción de eliminaciones por ronda mediante regresión lineal y clasificación del ganador de una ronda con Random Forest. Incluye evaluación y persistencia de modelos con Joblib. | 2024 |
| [Iris — Clustering](./iris-clustering/) | Comparación de K-Means, clustering aglomerativo y DBSCAN mediante Silhouette Score y visualización de agrupaciones. | 2024 |
| [Housing — Análisis y predicción inmobiliaria](./housing/) | Proyecto basado en CRISP-DM que integra análisis exploratorio, predicción de precios, clasificación de la variable `prefarea` y segmentación de propiedades. | 2025 |

### Housing

Proyecto colaborativo desarrollado en cuatro etapas, con notebooks, dataset y documentación complementaria.

| Notebook | Contenido |
| --- | --- |
| [Eva1.ipynb](./housing/Eva1.ipynb) | Estadística descriptiva, correlaciones, análisis de valores atípicos y normalización con MinMaxScaler. |
| [Eva2.ipynb](./housing/Eva2.ipynb) | Comparación de modelos de regresión y clasificación, codificación de variables y balanceo con SMOTE. |
| [Eva3.ipynb](./housing/Eva3.ipynb) | Segmentación con K-Means, método del codo, Silhouette Score y visualización con PCA. |
| [ET.ipynb](./housing/ET.ipynb) | Integración de clasificación supervisada y clustering en el examen transversal. |

## Tecnologías y herramientas

| Área | Herramientas y técnicas |
| --- | --- |
| Lenguaje y entorno | Python, Jupyter Notebook, Google Colab |
| Análisis de datos | Pandas, NumPy, SciPy |
| Visualización | Matplotlib, Seaborn |
| Aprendizaje supervisado | Scikit-learn, regresión lineal, regresión logística, árboles de decisión, Random Forest, KNN |
| Aprendizaje no supervisado | K-Means, Agglomerative Clustering, DBSCAN, PCA |
| Preprocesamiento | StandardScaler, MinMaxScaler, LabelEncoder, SMOTE (imbalanced-learn) |
| Persistencia de modelos | Joblib |
| Metodología | CRISP-DM |

## Competencias

- Exploración, limpieza, transformación y visualización de datos.
- Entrenamiento y comparación de modelos de regresión y clasificación.
- Segmentación de datos mediante algoritmos de clustering.
- Evaluación de modelos con MAE, MSE, RMSE, R², accuracy, precision, recall, F1-score, matrices de confusión y Silhouette Score.
- Documentación de procedimientos y resultados de modelado.

## Ejecución

Los notebooks fueron desarrollados en Google Colab. Para reproducirlos, se pueden abrir en Colab o adaptar las celdas de carga de datos a un entorno Jupyter local. Las dependencias principales son `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`, `scikit-learn`, `imbalanced-learn` y `joblib`.

- Counter-Strike: cargar el CSV de su carpeta mediante la celda de carga de archivos.
- Iris: el conjunto de datos se obtiene directamente de `sklearn.datasets.load_iris`.
- Housing: utilizar `Housing.csv` en el directorio de trabajo y omitir las celdas de descarga mediante Kaggle. No se incluyen credenciales de API.

## Alcance

Se conservan los notebooks académicos originales y sus resultados históricos, junto con la documentación disponible. Algunos trabajos fueron realizados en equipo. Los resultados no constituyen una validación independiente ni modelos desplegados en producción.

Como oportunidades de mejora quedan la prevención de fuga de datos, la aplicación de SMOTE únicamente sobre datos de entrenamiento, la evaluación de clustering con las características originales y la revisión de la coherencia entre métricas y conclusiones.
