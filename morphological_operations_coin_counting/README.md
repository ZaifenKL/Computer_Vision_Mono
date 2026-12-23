# Morphological Operations — Touching Coin Counting

Classical computer vision project in Python (OpenCV, NumPy) that segments and counts coins that touch each other in a photograph, using morphological operations instead of a trained model.

Author: Zaifen King Loeza · December 2026

## Objective

Count touching coins in a single image by cleaning the segmentation mask with morphological operations and separating objects with connected components, distinguishing real coins from residual noise by component area.

## Pipeline

1. Load image (`data/coins.jpeg`)
2. Convert to grayscale
3. Gaussian blur (5x5) to reduce noise and glare
4. Otsu thresholding for automatic binarization
5. Morphological opening to remove small noise
6. Morphological closing to fill gaps inside coins
7. Hole filling
8. Connected-components analysis and area-based filtering

## Results

- Otsu threshold calculated automatically: **132.0**
- Opening: elliptical kernel **7x7** selected; white pixels went from 1,351,716 to 1,347,383 (**0.32% removed**)
- Closing: kernel **3x3** selected after evaluating 3, 5, 7 and 9
- Hole filling: 19,695 pixels filled (**+1.457%**)
- Connected components: **27 detected** — **13 large components** with areas between 56,509 and 219,420 pixels, and 14 small components between 20 and 340 pixels identified as residual noise

## Honest limitations

- The largest components (219,420 and 180,767 pixels) are much bigger than the typical coin cluster (~77k–80k), which indicates some touching coins remain merged into a single component. Erosion-based separation is the next step to resolve merged coins before reporting a final count.
- The method depends on a dark, uniform background and even lighting; strong shadows or overlapping coins break the Otsu segmentation.

## Project structure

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

## How to run

Open `morphological_operations_coin_counter.ipynb` in Jupyter or Google Colab, upload `data/coins.jpeg` when prompted, and run the cells in order. Requirements: Python, OpenCV, NumPy, Matplotlib.

## Skills demonstrated

- Otsu automatic thresholding
- Morphological opening and closing with kernel-size comparison
- Hole filling
- Connected-components analysis with area-based noise filtering
- Honest result interpretation: merged components and method limits

Part of the [Computer Vision portfolio](https://github.com/ZaifenKL/Computer_Vision_Mono).
