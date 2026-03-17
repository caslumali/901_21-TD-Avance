# Sentinel-2 Forest Classification

Python workflow for supervised forest species classification using Sentinel-2 time series and BD Forêt data in southern France.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![GDAL](https://img.shields.io/badge/GDAL-5CAE58?style=flat)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![QGIS](https://img.shields.io/badge/QGIS-589632?style=flat&logo=qgis&logoColor=white)

---

## Overview

This repository contains a supervised classification workflow for mapping forest species in the Toulouse region using Sentinel-2 time series and BD Forêt training data.

The work explores:

- pixel-level classification from multitemporal Sentinel-2 stacks
- stand-level aggregation of predictions
- Random Forest modelling
- classification evaluation under strong class imbalance

---

## Method

The workflow includes:

1. filtering and preparing BD Forêt polygons
2. building multitemporal Sentinel-2 raster stacks
3. deriving NDVI time-series products
4. analysing sample quality and class balance
5. training and evaluating Random Forest models

The implementation emphasizes transparent preprocessing and efficient raster handling.

---

## Repository structure

```text
sentinel2-forest-classification/
|-- scripts/
|-- libsigma/
|-- results/
|-- rapport/
|-- arborescence.txt
`-- README.md
```

---

## Key outputs

- multitemporal raster stacks
- NDVI-derived products
- classification metrics and confusion matrices
- forest-species maps at different aggregation levels

---

## Why this repo matters

This repository shows:

- remote sensing classification in Python
- multitemporal feature engineering
- machine-learning evaluation for geospatial data
- practical handling of memory-intensive raster workflows

---

## Context

This project was developed during the SIGMA MSc as part of an advanced remote-sensing module.
