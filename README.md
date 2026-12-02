
# PCA and Moran's I Feature Analysis

## Overview

This repository provides supplementary feature-space analyses evaluating the EMG representations learned through the proposed EMG-first two-stage training strategy compared with direct joint training from scratch.

The analyses were conducted to investigate the spatial organization of learned EMG representations and their association with ground-truth knee-angle values.

## Analyses

### 1. PCA Visualization

PCA-based visualizations are provided for:

- One-step prediction.
- 50-step prediction.

Training and validation representations are visualized separately and color-coded according to the corresponding ground-truth knee-angle values.

### 2. Moran's I Analysis

Moran's I was calculated to quantify the spatial autocorrelation of ground-truth knee-angle values in the PCA-projected feature space.

The analysis compares:

- Two-Stage training.
- Direct joint training from scratch.

Both training and validation representations are evaluated under the 50-step prediction setting.

The analysis uses:
- 10 nearest neighbors (KNN).
- 50 repeated subsampling iterations.
- 80% subsampling fraction.

## Repository Contents

- `PCA_and_Morans_I_Feature_Analysis.ipynb`: Complete analysis notebook.
- `Moran_I_50Step_Summary.csv`: Summary of Moran's I results.
- `Moran_I_50Step_All_Repeats.csv`: Results from all subsampling iterations.
- `PCA_One_Step_Comparison.pdf`: One-step PCA comparison.
- `PCA_50_Step_Comparison.pdf`: 50-step PCA comparison.

## Reproducibility

The notebook contains the code used for PCA visualization and Moran's I analysis.

The original input data are not included in this repository.

## Citation

This repository contains supplementary analyses associated with the revised manuscript.
