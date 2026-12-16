# Mount Dana Panorama Reconstruction

Reconstrucción panorámica de imágenes mediante técnicas clásicas de visión por computadora utilizando OpenCV.

## Descripción

Este proyecto implementa un flujo completo de reconstrucción panorámica a partir de múltiples fotografías superpuestas del Monte Dana. Se emplean algoritmos de detección y descripción de características para identificar correspondencias entre imágenes, estimar transformaciones geométricas robustas y generar una imagen panorámica unificada.

## Objetivo

Generar una panorámica de alta calidad utilizando técnicas de visión por computadora para detectar, emparejar y alinear características visuales presentes en un conjunto de imágenes.

## Habilidades Demostradas

- Detección de esquinas con Harris
- Detección de puntos clave con ORB
- Extracción de descriptores con SIFT
- Emparejamiento de características (Feature Matching)
- Eliminación de correspondencias erróneas mediante RANSAC
- Estimación de homografías
- Registro y alineamiento de imágenes
- Reconstrucción panorámica (Image Stitching)

## Tecnologías Utilizadas

- Python
- OpenCV
- NumPy
- Matplotlib
- Jupyter Notebook

## Estructura del Proyecto

```text
.
├── mount_dana_panorama_reconstruction.ipynb
├── data/
│   ├── panoramica1.jpeg
│   ├── panoramica2.jpeg
│   └── panoramica3.jpeg
├── outputs/
│   ├── ORB-2kfeats.png
│   ├── ORB-5kfeats.png
│   ├── ORB2K-outliersvisibles.png
│   ├── seleccionadas.png
│   └── panorama_final.png
├── report.pdf
└── README.md
```

## Metodología

1. Carga y preprocesamiento de imágenes.
2. Conversión de las imágenes a escala de grises.
3. Detección de esquinas mediante el algoritmo de Harris.
4. Identificación de puntos clave utilizando ORB.
5. Extracción y comparación de descriptores con SIFT.
6. Emparejamiento de características entre imágenes.
7. Filtrado de correspondencias incorrectas mediante RANSAC.
8. Estimación de homografías para el alineamiento geométrico.
9. Generación de la panorámica final mediante image stitching.

Harris corner detection used a relative threshold of 0.01 (1% of the maximum Harris response, blockSize=2, ksize=3, k=0.04), chosen to keep strong, repeatable corners without saturating the image with weak points.

## Resultados

El proyecto demuestra cómo técnicas clásicas de visión por computadora pueden combinar múltiples fotografías superpuestas en una única representación panorámica. La utilización de métodos robustos de detección y emparejamiento permite estimar transformaciones geométricas precisas y minimizar errores de alineamiento.

## Conceptos de Computer Vision

- Feature Detection
- Feature Description
- Feature Matching
- Homography Estimation
- Geometric Transformations
- Outlier Rejection
- Image Registration
- Panorama Generation

## Aplicaciones

- Fotografía panorámica
- Cartografía y sistemas geoespaciales
- Reconstrucción visual de escenas
- Robótica y navegación
- Sistemas de realidad aumentada
- Procesamiento digital de imágenes

## Autor

**Zaifen King Loeza**
