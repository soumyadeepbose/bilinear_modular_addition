# bilinear_modular_addition
In this repo, we (more like I) aim to interpret modular addition through the lens of bilinear MLPs and Fourier domain analysis.

## Overview

This project trains a bilinear MLP on modular addition (mod 113) and analyzes the learned representations through:
- **Bilinear interaction matrices** - Understanding how the model composes input features
- **Eigenvector decomposition** - Revealing the structure of learned interaction patterns
- **Fourier basis analysis** - Discovering whether the model learns discrete Fourier features
- **HOSVD decomposition** - Uncovering low-rank structure in the bilinear tensor

## Features

- Interactive Plotly visualizations for exploring learned representations
- Weight pattern analysis with cosine fitting
- Component-wise analysis of network weights
- Comprehensive eigenvalue and frequency spectrum analysis

## Status

🚧 **Code will be uploaded soon**

📝 **A detailed LessWrong post will be published soon**

## Model Architecture

The project uses a simple bilinear architecture:
1. Project one-hot inputs through separate weight matrices (W and V)
2. Compute element-wise product (bilinear interaction)
3. Project to output logits

This architecture naturally exposes the learned bilinear structure, making it ideal for interpretability analysis.

---
