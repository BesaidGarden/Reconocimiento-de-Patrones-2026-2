# Reconocimiento de Patrones (2026-2)

Repositorio dedicado al curso de **Reconocimiento de Patrones** para la licenciatura en **Ciencia de Datos** de la **UNAM**, impartido en el **Instituto de Investigaciones en Matemáticas Aplicadas y en Sistemas (IIMAS)**.

Este espacio contiene implementaciones, ejercicios y proyectos enfocados en:

* Preprocesamiento de imágenes.
* Extracción de características.
* Selección de características y reducción de dimensionalidad.
* Modelos de clasificación.
* Agrupación (*clustering*) y representación de imágenes.
* Diseño de sistemas de reconocimiento de patrones.

Cada práctica incluye el notebook de Jupyter (`.ipynb`) con el código y los resultados, y el reporte en PDF.

---

## Prácticas Realizadas

### [RP_P1] Preprocesamiento de datos y extracción de características

En esta práctica se exploraron las distintas etapas del procesamiento de datos de diversa índole,
abarcando desde datos tabulares hasta imágenes y señales electrocardiográficas. Este proceso es
fundamental para la creación y diseño de sistemas de reconocimiento de patrones.

### [RP_P2] Extracción de características mediante LBP

En esta práctica se implementó el método de Patrones Binarios Locales (LBP) para la extracción
de características. A partir del análisis de los histogramas LBP generados, se compararon distintos
modelos de clasificación y se evaluó su exactitud.

### [RP_P3] Selección de características

Sobre el conjunto de expresión genética de leucemia de Golub et al. (1999) (72 muestras, 7129 genes),
se implementaron desde cero tres métodos de selección y reducción de características: el criterio
de separabilidad de **Fisher**, la **búsqueda secuencial hacia adelante (SFS)** con validación cruzada
e interrupción temprana, y **PCA** tras eliminar características altamente correlacionadas.
Los subconjuntos obtenidos se compararon con un clasificador KNN en exactitud, F1-macro y tiempo de cómputo.

### [RP_P4] Clasificadores

Se compararon los clasificadores **KNN**, **Árboles de Decisión** y **SVM** sobre los conjuntos
*Breast Cancer Wisconsin Diagnostic* y *Parkinsons* (UCI). El flujo incluye limpieza de
outliers, estandarización, balanceo con SMOTE y PCA dentro de un *pipeline*, búsqueda de
hiperparámetros con `GridSearchCV`, y evaluación mediante reportes de clasificación, matrices de
confusión, fronteras de decisión y curvas ROC. En el conjunto de Parkinson la evaluación se hace
por sujeto, para que las grabaciones de una misma persona no aparezcan en entrenamiento y prueba.

### [RP_P5] Agrupación y Clasificación

Se implementó el modelo de **bolsa de palabras visuales (Bag of Visual Words)** para clasificar
imágenes de tres categorías de Caltech101 (*airplanes*, *car_side*, *Motorbikes*): extracción de
descriptores **SIFT**, construcción del vocabulario visual con **k-means**, representación de cada
imagen como histograma normalizado y clasificación con **SVM** y **Random Forest**, comparando
distintos tamaños de vocabulario (k = 50, 200, 500).

---

## Requisitos

Los notebooks se ejecutaron con Python 3 y las siguientes bibliotecas:

```
numpy pandas matplotlib seaborn scipy scikit-learn imbalanced-learn
opencv-python torch torchvision ucimlrepo
```

Los conjuntos de datos se descargan automáticamente al ejecutar cada notebook (OpenML, UCI,
scikit-learn y torchvision). En la P5, Caltech101 se descarga en `data/`, carpeta que no se incluye
en el repositorio.

---

## Autor
* **Besaid** - [BesaidGarden](https://github.com/BesaidGarden)
