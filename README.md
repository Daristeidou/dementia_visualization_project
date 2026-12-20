# Project Title: Visualizing Brain Regions Typically Associated with Dementia

**Author:** Demi (Dimitriana) Aristidou

**Date:** 20 December 2026

**Data Source:** [Neurosynth - Dementia](https://neurosynth.org/analyses/terms/dementia/)

## Project Description 
This project visualizes brain regions typically associated with dementia using anatomical and functional MRI data obtained from Neurosynth. The functional data are overlaid on the anatomical MRI scan using Nilearn. Nibabel is used to load and extract the functional MRI data and a histogram is created using Matplotlib to demonstrate the distribution of positive voxel Z-scores.

## Table of Contents
Data:
- **dementia_project.ipynb:** Jupyter notebook containing the Python code, documentation and visualizations.
- **anatomical.nii:** Structural MRI representing the anatomy of the human brain.
- **dementia_uniformity-test_z_FDR_0.01.nii:** Functional MRI statistical map obtained from the Neurosynth uniformity test for dementia.
- **README.md:** Documentation describing the project and its contents.

## Python Packages Used
- Glob
- Nibabel
- Nilearn
- Matplotlib
