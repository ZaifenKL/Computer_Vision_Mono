# Reconocimiento Visual mediante Detección y Descripción de Características en Google Street View del Palacio Postal de la Ciudad de México

Aplicación de Harris y ORB para la identificación de puntos clave, descriptores y el análisis de características visuales en entornos urbanos.

## Descripción

Este proyecto analiza dos perspectivas del Palacio Postal de la Ciudad de México obtenidas de Google Street View. El pipeline completo detecta esquinas con Harris comparando umbrales, detecta y describe puntos clave con ORB y SIFT, empareja características entre ambas vistas con BFMatcher y kNN filtrando con la prueba de razón de Lowe, y verifica geométricamente las correspondencias con RANSAC y estimación de homografía. Finalmente, compara ORB vs SIFT mediante métricas de correspondencias e inliers y visualiza los resultados.

## Objetivo

Identificar y emparejar características visuales del Palacio Postal entre dos vistas de Google Street View, comparando la detección de esquinas con Harris y los detectores/descriptores ORB y SIFT, para evaluar qué tan bien reconocen el mismo edificio urbano desde dos puntos de vista distintos mediante correspondencias, inliers y verificación geométrica con RANSAC.

## Habilidades Demostradas

- Detección de esquinas con Harris y comparación de umbrales
- Detección de puntos clave y descriptores binarios con ORB (BRIEF, Hamming)
- Detección de puntos clave y descripción con SIFT
- Emparejamiento de características con BFMatcher y kNN
- Prueba de razón de Lowe
- Verificación geométrica con RANSAC y estimación de homografía
- Análisis comparativo ORB vs SIFT con métricas de correspondencias e inliers
- Visualización de resultados

## Tecnologías Utilizadas

- Python
- OpenCV
- NumPy
- Matplotlib
- Jupyter Notebook (Google Colab)

## Estructura del proyecto

```text
visual_recognition_for_street_view/
├── Visual_Recognition_Applied_to_Google_Street_View.ipynb
├── data/
│   ├── museo_palacio_postal1.png
│   ├── museo_palacio_postal2.png
│   ├── identificacion_visual_keypoints.png
│   └── pipeline.png
├── docs/
│   └── Visual_Recognition_through_feature_detection_in_google_street_view.docx
├── outputs/
│   ├── algoritmo_de_Harris.png
│   ├── orb_puntosclave.png
│   ├── orb_correspondencias.png
│   ├── sift_puntosclave.png
│   ├── sift_correspondencias.png
│   └── sift_correspondencias_simplificado.png
└── readme.md
```

## Metodología

1. Carga de las dos perspectivas de Google Street View.
2. Conversión a escala de grises.
3. Detección de esquinas con Harris (blockSize=2, ksize=3, k=0.04) comparando tres umbrales relativos: 0.008, 0.01 y 0.02.
4. Detección de puntos clave y descriptores con ORB (nfeatures=2000, edgeThreshold=30).
5. Emparejamiento con BFMatcher y distancia de Hamming, filtrado con la prueba de razón de Lowe.
6. Verificación geométrica con RANSAC (umbral de reproyección 5.0) y estimación de homografía.

## Resultados

### Harris: efecto del umbral

Píxeles marcados como esquinas en la máscara dilatada:

| Umbral relativo | Imagen 1 | Imagen 2 |
|---|---|---|
| 0.008 | 43,611 | 12,745 |
| 0.01 | 36,577 | 10,485 |
| 0.02 | 20,633 | 5,798 |

Al pasar de 0.008 a 0.02, los píxeles marcados bajan 52.7% en la Imagen 1 y 54.5% en la Imagen 2. El umbral 0.02 elimina el ruido de cables, personas y vehículos, conservando las esquinas de la arquitectura. Se usó el mismo umbral relativo para ambas imágenes, ya que al expresarse como fracción de la respuesta máxima se adapta al contraste de cada vista. En el proyecto Mount Dana de este repositorio se usó 0.01.

### ORB y RANSAC

- Puntos clave ORB: 2,000 en cada perspectiva (tope de nfeatures alcanzado).
- Correspondencias aceptadas con la prueba de razón de Lowe: 37.
- Inliers tras RANSAC: 7 de 37 (18.92%).
- Correspondencias iniciales con SIFT: 423.
- Inliers tras RANSAC con SIFT: 236 de 423 (55.8%).

El porcentaje de inliers es bajo por dos razones: la fachada del Palacio Postal es repetitiva (ventanas y arcos casi idénticos generan descriptores ambiguos) y la homografía asume una escena plana, mientras que el edificio es tridimensional y se observa desde dos ángulos; RANSAC rescata los puntos del plano dominante, como la cornisa y la marquesina.

Comparación ORB vs SIFT:

| Método | Correspondencias iniciales | Inliers tras RANSAC | Porcentaje de inliers |
|---|---|---|---|
| ORB | 37 | 7 | 18.92% |
| SIFT | 423 | 236 | 55.8% |

SIFT produjo más de 11 veces las correspondencias y unas 34 veces los inliers de ORB en este par de imágenes, con la salvedad de parámetros distintos.

## Trabajo futuro

- Probar matriz fundamental como modelo geométrico alternativo a la homografía.
- Contar esquinas de Harris por componentes conectados en lugar de píxeles marcados.

## Autor

**Zaifen King Loeza**
