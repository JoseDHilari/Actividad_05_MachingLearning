# Actividad 05 – Aprendizaje de Máquina

**Universidad Nacional del Altiplano – Puno**  
**Escuela Profesional de Ingeniería de Sistemas**  
**Curso:** Aprendizaje de Máquina – IX Ciclo, Grupo B  
**Docente:** Ing. Mayenka Fernandez Chambi  

---

## Descripción del proyecto

Este repositorio contiene el desarrollo práctico de tres aplicaciones de aprendizaje automático no supervisado y reducción de dimensionalidad implementadas en Python con `scikit-learn`:

1. **Clustering Jerárquico (`20 Newsgroups`):** Agrupamiento de documentos de noticias mediante TF-IDF, reducción de dimensionalidad con TruncatedSVD y comparación de tres criterios de enlace (*Average*, *Complete* y *Ward*).
2. **Reconocimiento Facial con Eigenfaces y PCA (`Olivetti Faces`):** Sistema de reconocimiento facial basado en Análisis de Componentes Principales (PCA) para la extracción de *Eigenfaces* y clasificación mediante SVM (sin uso de redes neuronales).
3. **Sistema Recomendador de Artículos (`NMF` + Similitud del Coseno):** Descubrimiento de temas latentes mediante Factorización de Matrices No Negativas (NMF) y recomendación de artículos similares mediante similitud del coseno.

---

## Estructura del repositorio

```text
.
├── clustering_20newsgroups.ipynb
├── eigenfaces_PCA_vF.ipynb
├── recomendador_articulos_nmf.ipynb
├── requirements.txt
└── README.md
```

---

## Requisitos e instalación

Se recomienda **Python 3.10 o superior**. Para instalar las dependencias necesarias:

```bash
pip install -r requirements.txt
```

También es posible abrir y ejecutar cada notebook directamente en **Google Colab** o **Jupyter Notebook / JupyterLab** ejecutando las celdas en orden secuencial.

---

## Datasets utilizados

Los conjuntos de datos se descargan automáticamente a través de `sklearn.datasets` (requiere conexión a Internet en la primera ejecución):

- `fetch_20newsgroups`: Colección de documentos de texto distribuidos en 20 categorías temáticas (utilizado en los Casos 1 y 3).
- `fetch_olivetti_faces`: 400 imágenes faciales en escala de grises de 64 × 64 píxeles correspondientes a 40 personas (utilizado en el Caso 2).

---

## Resumen de resultados obtenidos

### Caso 1: Clustering Jerárquico (20 Newsgroups)
- **Documentos procesados:** 17,131 (20 categorías).
- **Preprocesamiento:** TF-IDF (3,000 características) + TruncatedSVD (50 componentes, varianza explicada acumulada: `0.106`).
- **Comparación de criterios de enlace (distancia euclidiana):**

| Método de enlace | Silhouette | ARI | NMI |
| :--- | :---: | :---: | :---: |
| **Average** | 0.3011 | 0.0000 | 0.0123 |
| **Ward** | 0.0451 | **0.0934** | **0.2974** |
| **Complete** | 0.0238 | 0.0062 | 0.0542 |

- **Hallazgo principal:** Aunque *Average* obtuvo el mayor Silhouette, concentró el 99.18 % de los documentos (16,991) en un solo clúster. **Ward** demostró ser el método más exitoso al lograr la mayor concordancia con las categorías reales (ARI = `0.0934`, NMI = `0.2974`).

### Caso 2: Reconocimiento Facial con Eigenfaces y PCA (Olivetti Faces)
- **División de datos:** 300 imágenes de entrenamiento y 100 de prueba (estratificado).
- **Reducción de dimensionalidad:** De 4,096 píxeles a 150 componentes principales (varianza explicada acumulada: `97.2 %`).
- **Clasificación (SVM con kernel RBF):**

| Componentes PCA | Accuracy (Prueba) |
| :---: | :---: |
| 25 | 0.9500 |
| 50 | 0.9500 |
| **100** | **0.9800** |
| 150 | 0.9700 |

- **Hallazgo principal:** La mejor configuración fue **100 componentes PCA + SVM**, alcanzando un **98.00 % de exactitud** (F1-score macro de `0.98`), cumpliendo la restricción de no emplear redes neuronales.

### Caso 3: Recomendador de Artículos (NMF + Similitud del Coseno)
- **Muestra procesada:** 2,500 artículos (matriz TF-IDF de `2500 × 5000`).
- **Modelado de temas:** NMF con **20 temas latentes** (`W: 2500 × 20`, `H: 20 × 5000`).
- **Ejemplo de recomendación (Artículo #10 – `comp.graphics`):**
  1. Artículo `173` (`comp.graphics`) – Similitud: **0.9977**
  2. Artículo `843` (`comp.windows.x`) – Similitud: **0.9909**
  3. Artículo `1916` (`comp.windows.x`) – Similitud: **0.9903**
  4. Artículo `1638` (`comp.windows.x`) – Similitud: **0.9891**
  5. Artículo `13` (`comp.graphics`) – Similitud: **0.9873**

---

## Integrantes

- Hilari Abarca José Diego
- Luna Luque Paolo Boris
- Quispe Torres Alex Junior
- Riva Ticona Ludwing
