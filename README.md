# 2D Crack AI Dataset  
**AI-Driven Visual Inspection System for Crack Characterisation and Strength Estimation of Lime Mortar**

## Repository Overview

This repository will host the dataset associated with the paper:

**“AI-Driven Visual Inspection System for Crack Characterisation and Strength Estimation of Lime Mortar”**

The dataset was built under a controlled three-point bending setup and is designed to support research on crack detection, crack quantification, and strength estimation in lime mortar specimens. It includes visual data from the experimental acquisition system together with synchronised mechanical sensor measurements.

The repository focuses on two main data components:

- **Left-view images**: the primary visual input used by the computer vision pipeline.
- **Sensor data**: the synchronised mechanical measurements associated with each acquisition stage.

Although stereo image pairs were captured during the experiments, the **left view** is the main image source used for downstream crack analysis, while the **right view** was retained for traceability and consistency checks. In parallel, the sensor stream provides the mechanical context linked to each visual observation, preserving explicit image-to-measurement correspondence across the experiment.

---
## Proposed Pipeline

<p align="center">
  <img src="figures/pipeline_overview.png" alt="Overview of the proposed AI-driven crack inspection pipeline" width="900">
</p>

<p align="center">
  <em>Overview of the proposed AI-driven visual inspection pipeline for crack characterisation, crack quantification, and strength estimation of lime mortar specimens.</em>
</p>
---

## Abstract

Quantifying crack damage and estimating residual strength in cementitious materials is essential for objective structural integrity assessment, particularly in heritage structures built with lime mortars. However, current inspections often rely on subjective visual evaluation and heuristic measurements, leading to limited repeatability and weak correlation with the mechanical state of the material. This repository accompanies a study that presents an AI-driven visual inspection pipeline linking image-based crack characterisation with mechanical strength estimation under controlled three-point bending tests. The dataset includes visual acquisitions and synchronised mechanical measurements collected during incremental loading experiments. It was designed to support reproducible research in crack detection, instance segmentation, crack metrology, and mechanically informed structural diagnosis.

---

## Release Schedule

**Planned public release:** **July 2026**  
**Availability condition:** The dataset will be made publicly available **after the conference presentation has taken place**.

> A more precise release date and final repository contents will be announced in this README once the conference schedule is completed.

---

## Dataset Summary

The dataset was collected during incremental loading experiments under controlled laboratory conditions. Each sample preserves synchronisation between visual crack evolution and mechanical response.

### Left View
The **left camera view** is the main visual input used throughout the proposed pipeline. After calibration, stereo pairs were acquired simultaneously to maintain stable geometry and epipolar consistency. For the released dataset, the left view is intended as the principal source for:

- crack detection,
- instance segmentation,
- crack length estimation,
- crack orientation analysis, and
- downstream structural assessment.

### Sensor Data
The sensor data contains the **mechanical measurements synchronised with the image acquisitions**. These signals provide the structural and loading context associated with each crack instance and are intended to support multimodal analysis, especially for:

- crack-to-mechanical-state correspondence,
- damage modelling,
- residual strength estimation, and
- reproducible benchmarking of visual–mechanical SHM pipelines.

---



## Citation

If you use this dataset or repository in your research, please cite the associated paper:

```bibtex
@inproceedings{araujo2026crackai,
  title     = {AI-Driven Visual Inspection System for Crack Characterisation and Strength Estimation of Lime Mortar},
  author    = {Araujo, Steven and Aristizabal, Yeins and Rodríguez, Edison and Arévalo, Nick and Encalada, Roberto and Sayadi, Sina and Azua-Gonzalez, Carlos X. and De Nardi, Cristina and Vintimilla, Boris X.},
  year      = {2026},
  note      = {Dataset release planned for July 2026 after conference presentation}
}
