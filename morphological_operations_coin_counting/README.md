# 🪙 Operaciones Morfológicas — Conteo de Monedas que se Tocan

Proyecto de visión por computadora clásica en Python (OpenCV, NumPy) que segmenta y cuenta monedas que se tocan entre sí en una fotografía, utilizando operaciones morfológicas en lugar de un modelo entrenado.

---

## 📌 Descripción

Este proyecto implementa un pipeline clásico de visión por computadora para segmentar monedas que se tocan entre sí en una sola imagen. La máscara de segmentación se limpia con operaciones morfológicas y los objetos se separan mediante componentes conectados, distinguiendo las monedas reales del ruido residual por el área de cada componente.

---

## 🎯 Objetivo

Contar monedas que se tocan en una sola imagen limpiando la máscara de segmentación con operaciones morfológicas y separando los objetos con componentes conectados, distinguiendo las monedas reales del ruido residual por el área del componente.

---

## 🧠 Habilidades Demostradas

- Umbralización automática de Otsu
- Apertura y cierre morfológicos con comparación de tamaños de kernel
- Relleno de huecos (hole filling)
- Análisis de componentes conectados con filtrado de ruido por área
- Interpretación honesta de resultados: componentes fusionados y límites del método

---

## 🛠️ Tecnologías Utilizadas

- Python
- OpenCV
- NumPy
- Matplotlib
- Jupyter / Google Colab

Para ejecutarlo, abrir `morphological_operations_coin_counter.ipynb` en Jupyter o Google Colab, subir `data/coins.jpeg` cuando se solicite y ejecutar las celdas en orden.

---

## 📁 Estructura del Proyecto

```text
morphological_operations_coin_counting/
├── data/
│   └── coins.jpeg
├── docs/
│   └── Morphological_Operation_Coin_Counter.docx
├── ouputs/
│   └── result figures (grayscale, Otsu, opening/closing comparisons, hole filling)
└── morphological_operations_coin_counter.ipynb
```

---

## 🔬 Metodología

1. Cargar la imagen (`data/coins.jpeg`)
2. Convertir a escala de grises
3. Desenfoque gaussiano (5x5) para reducir ruido y brillo
4. Umbralización de Otsu para binarización automática
5. Apertura morfológica para eliminar ruido pequeño
6. Cierre morfológico para rellenar huecos dentro de las monedas
7. Relleno de huecos (hole filling)
8. Análisis de componentes conectados y filtrado por área

---

## 📊 Resultados

- Umbral de Otsu calculado automáticamente: **132.0**
- Apertura: kernel elíptico **7x7** seleccionado; los píxeles blancos pasaron de 1,351,716 a 1,347,383 (**0.32% eliminado**)
- Cierre: kernel **3x3** seleccionado después de evaluar 3, 5, 7 y 9
- Relleno de huecos: 19,695 píxeles rellenados (**+1.457%**)
- Componentes conectados: **27 detectados** — **13 componentes grandes** con áreas entre 56,509 y 219,420 píxeles, y 14 componentes pequeños entre 20 y 340 píxeles identificados como ruido residual

---

## 💡 Conceptos de Computer Vision

- Segmentación por umbralización automática (Otsu)
- Operaciones morfológicas: apertura y cierre
- Relleno de huecos en máscaras binarias
- Componentes conectados y filtrado por área

---

## 🚀 Aplicaciones

- Conteo de objetos que se tocan en una imagen
- Limpieza de máscaras de segmentación
- Separación de ruido residual de objetos reales por área

---

## 🔭 Trabajo futuro

- Los componentes más grandes (219,420 y 180,767 píxeles) son mucho mayores que el grupo típico de monedas (~77k–80k), lo que indica que algunas monedas que se tocan permanecen fusionadas en un solo componente. La separación basada en erosión es el siguiente paso para resolver las monedas fusionadas antes de reportar un conteo final.
- El método depende de un fondo oscuro y uniforme y de una iluminación pareja; las sombras fuertes o las monedas superpuestas rompen la segmentación de Otsu.

---

## 👩‍💻 Autor

**Zaifen King Loeza** · Diciembre 2026

Parte del [portafolio de Computer Vision](https://github.com/ZaifenKL/Computer_Vision_Mono).
