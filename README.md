# Deep Autoencoder for scRNA-Seq Dropout Imputation

This repository contains an end-to-end computational pipeline implemented in Python using **PyTorch** and **Scanpy** to perform denoising, dropout imputation, and cellular heterogeneity mapping on single-cell RNA sequencing (scRNA-seq) data.

## Project Overview
Single-cell transcriptomics faces severe technical constraints, primarily **dropout events** where expressed transcripts go undetected due to low sampling efficiency. This project bypasses this challenge by building a custom Deep Autoencoder that compresses sparse, high-dimensional gene expression profiles into a continuous 32-dimensional latent bottleneck, effectively filtering out experimental noise and restoring hidden biological signals.

## Features
- **Quality Control (QC):** Adaptive cellular filtering based on total count volumes and mitochondrial gene expression percentages (`MT-`).
- **Deep Architecture:** A Multi-Layer Perceptron (MLP) Autoencoder framework written natively in PyTorch.
- **Dimensionality Reduction:** Non-linear embedding extraction via Latent Space modeling.
- **Clustering & Visualization:** Graph-based community detection using the **Leiden Algorithm** mapped seamlessly onto **UMAP** manifolds.

## Technical Stack
- **Language:** Python 3.12
- **Deep Learning Framework:** PyTorch
- **Bioinformatics Ecosystem:** Scanpy, AnnData, Leidenalg
- **Dataset:** Human Peripheral Blood Mononuclear Cells (PBMC3k benchmark)

## Pipeline Architecture
1. **Data Ingestion:** Fetching raw counts from standard repositories.
2. **Preprocessing:** Normalization ($10^4$ counts per cell) and $\log(1+x)$ transformations.
3. **Training:** 20 epochs of optimization via the Adam optimizer minimizng Mean Squared Error (MSE) loss.
4. **Downstream Mapping:** Neighborhood graph construction over deep features followed by structural cell-type partitioning.

## How to Run
You can run this notebook directly on **Google Colab** without installing local dependencies. 
1. Clone this repository.
2. Open `project.ipynb` in Google Colab.
3. Run all cells sequentially.
