# ML Model for Synthetic Data Generation

This repository contains experiments and implementations of machine learning models for **synthetic data generation**.  
The goal is to explore different approaches for creating realistic artificial datasets that can be used for testing, simulation, or privacy-preserving applications.

---

## Features
- Implementation of generative models (GANs, cGANs, WGANs, VAEs, etc.)
- Support for both **time series** and **tabular data**
- Training and evaluation scripts with logging (TensorBoard support)
- Tools for visualization and quality assessment of generated data
- Configurable training pipeline (hyperparameters, architecture, datasets)

---

## Google Colab Usage
Most of the development and experiments for this project are done in **Google Colab**, which provides free GPU access and easy notebook sharing.  

- Notebooks in the `notebooks/` folder are designed to run directly on Colab.  
- You can open them by clicking the **“Open in Colab”** badge (to be added in each notebook).  
- Dependencies are handled via `requirements.txt` or inline Colab cells.  

Example:
```python
!pip install -r requirements.txt
