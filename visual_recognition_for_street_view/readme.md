# Reconocimiento Visual mediante Detección y Descripción de Características en Google Street View del Palacio Postal de la Ciudad de México

Aplicación de Harris y ORB para la identificación de puntos clave, descriptores y el análisis de características visuales en entornos urbanos.

## Descripción

Este proyecto analiza dos perspectivas del Palacio Postal de la Ciudad de México obtenidas de Google Street View. Se aplican técnicas clásicas de visión por computadora para detectar esquinas con Harris, identificar puntos clave y descriptores binarios con ORB, emparejar características entre ambas vistas y verificar geométricamente las correspondencias con RANSAC.

## Objetivo

Evaluar qué tan bien los métodos clásicos de detección y descripción de características reconocen el mismo edificio urbano desde dos puntos de vista distintos, cuantificando el efecto del umbral de Harris, la prueba de razón de Lowe y la verificación geométrica con RANSAC.

## Habilidades Demostradas

- Detección de esquinas con Harris y análisis de umbrales
- Detección de puntos clave y descriptores binarios con ORB
- Emparejamiento de características con distancia de Hamming
- Prueba de razón de Lowe
- Verificación geométrica con RANSAC y estimación de homografía
- Preprocesamiento: igualación de altura entre imágenes

## Tecnologías Utilizadas

- Python
- OpenCV
- NumPy
- Matplotlib
- Jupyter Notebook (Google Colab)

## Metodología

1. Carga de las dos perspectivas de Google Street View.
2. Igualación de altura entre imágenes conservando la proporción, para que la escala sea comparable.
3. Conversión a escala de grises.
4. Detección de esquinas con Harris (blockSize=2, ksize=3, k=0.04) comparando tres umbrales relativos: 0.008, 0.01 y 0.02.
5. Detección de puntos clave y descriptores con ORB (nfeatures=2000, edgeThreshold=30).
6. Emparejamiento con BFMatcher y distancia de Hamming, filtrado con la prueba de razón de Lowe.
7. Verificación geométrica con RANSAC (umbral de reproyección 5.0) y estimación de homografía.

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

El porcentaje de inliers es bajo por dos razones: la fachada del Palacio Postal es repetitiva (ventanas y arcos casi idénticos generan descriptores ambiguos) y la homografía asume una escena plana, mientras que el edificio es tridimensional y se observa desde dos ángulos; RANSAC rescata los puntos del plano dominante, como la cornisa y la marquesina.

## Trabajo futuro

- Comparar con SIFT sobre el mismo par de imágenes, con el mismo ratio y el mismo RANSAC.
- Probar matriz fundamental como modelo geométrico alternativo a la homografía.
- Contar esquinas de Harris por componentes conectados en lugar de píxeles marcados.

## Autor

**Zaifen King Loeza**
