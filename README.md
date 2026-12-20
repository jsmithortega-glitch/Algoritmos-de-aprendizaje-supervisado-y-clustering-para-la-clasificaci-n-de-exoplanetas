# Clasificación de exoplanetas: aprendizaje supervisado y clustering

Comparación de algoritmos de **aprendizaje supervisado** (con distintos métodos de selección de características) y de **clustering** para clasificar exoplanetas a partir de datos del Archivo de Exoplanetas de la NASA.

## Datos

- **Fuente:** dataset público de Kaggle [`adityamishraml/nasaexoplanets`](https://www.kaggle.com/datasets/adityamishraml/nasaexoplanets), archivo `cleaned_5250.csv`. Los notebooks lo descargan automáticamente con `kagglehub`, no hay que subirlo a mano.
- **Tamaño:** 5250 exoplanetas, 13 columnas (distancia, magnitud estelar, masa, radio, radio orbital, periodo orbital, excentricidad, año y método de descubrimiento, entre otras).
- **Variable objetivo:** `planet_type`, con 5 clases: Neptune-like (1825), Gas Giant (1630), Super Earth (1595), Terrestrial (195) y Unknown (5).
- **Partición usada en el notebook supervisado:** 3675 datos de entrenamiento, 787 de validación y 788 de prueba (70 / 15 / 15 %).

## Contenido

| Archivo | Qué hace |
|---|---|
| `Exoplanetas.ipynb` | Clasificación supervisada: regresión logística, Random Forest, SVM y KNN. |
| `Clustering.ipynb` | Agrupamiento no supervisado: K-Means, clustering jerárquico y DBSCAN. |

### `Exoplanetas.ipynb`

1. Exploración y limpieza de datos (valores nulos, variables categóricas y numéricas).
2. **Regresión logística** como modelo base: curvas ROC, curvas precisión-exhaustividad, evaluación, optimización de hiperparámetros y curvas de aprendizaje.
3. **Selección de características:**
   - Métodos de filtrado: Chi cuadrado, información mutua (MI) y ANOVA F.
   - Método embebido y método de envoltura (*wrapper*) para regresión logística, con comparación entre ellos.
4. **Random Forest, SVM y KNN** entrenados con las variables seleccionadas por ANOVA. Cada uno incluye curvas de aprendizaje, optimización de hiperparámetros y curvas ROC.
5. Comparación final y elección del mejor modelo.

### `Clustering.ipynb`

1. Detección de valores atípicos (*outliers*).
2. **K-Means:** número de clusters por el método del codo, por silueta y por *grid search*, cada uno con sus curvas de aprendizaje.
3. **Clustering jerárquico** con optimización de hiperparámetros.
4. **DBSCAN** con optimización de hiperparámetros.

Al ejecutarse, el notebook de clustering guarda varios archivos `.csv` con las métricas y los resultados de cada optimización.

## Cómo ejecutarlo

Los notebooks se desarrollaron en **Google Colab**:

1. Abre el notebook en [Google Colab](https://colab.research.google.com/) (*Archivo → Abrir cuaderno → GitHub*, pega la URL del repositorio).
2. Ejecuta las celdas en orden. La primera instala/importa las librerías y descarga los datos.

Para correrlo en tu computador necesitas Python 3 con `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn` y `kagglehub`.

## Autoría

**Autor:** Jhullian Ortega. Universidad del Cauca, junio de 2025.
