# 🌙 URetinex-Net IllumiBoost

### Retinex-Based Deep Unfolding Network for Low-Light Image Enhancement

URetinex-Net IllumiBoost is a deep learning-based image enhancement project designed to improve the visibility and quality of images captured under low-light conditions.

The project combines **Retinex theory** with a **deep unfolding network** to decompose low-light images into illumination and reflectance components, refine these components, and reconstruct a visually enhanced image while preserving important details and reducing noise.

---

## 📌 Overview

Images captured in low-light environments often suffer from:

- Poor visibility
- Low contrast
- Noise amplification
- Color distortion
- Loss of fine details

Traditional enhancement techniques such as histogram equalization and contrast enhancement can improve brightness but may introduce artifacts, amplify noise, or produce unnatural colors.

**URetinex-Net** addresses these challenges by combining the interpretability of Retinex-based image decomposition with the learning capability of deep neural networks.

---

## 🎯 Objectives

The main objectives of this project are:

- Enhance images captured under low-light conditions.
- Improve brightness and contrast.
- Reduce noise and unwanted artifacts.
- Preserve fine image details and textures.
- Maintain natural color representation.
- Separate illumination and reflectance components.
- Iteratively refine image components using deep unfolding.
- Evaluate enhancement quality using quantitative and qualitative metrics.

---

## 🧠 Core Concept

URetinex-Net is based on **Retinex theory**, which represents an image using two major components:


  #        Low-Light Image
  #              │
  #              ▼
  #   ┌─────────────────────┐
 #    │ Initialization      │
 #    │ Module              │
 #    └──────────┬──────────┘
 #               │
#       ┌────────┴────────┐
#       ▼                 ▼
 Reflectance (R)    Illumination (L)
        │                 │
        └────────┬────────┘
                 ▼
      ┌─────────────────────┐
      │ Deep Unfolding      │
      │ Optimization        │
      │ Module              │
      └──────────┬──────────┘
                 │
                 ▼
      Illumination Adjustment
                 │
                 ▼
          Enhanced Image

##⚙️ Model Architecture
1. Initialization Module

The initialization module estimates the initial:

Reflectance component
Illumination component

A fully convolutional network is used to generate initial estimates while attempting to preserve image statistics and minimize color distortion.

2. Unfolding Optimization Module

The unfolding optimization module is the core of the architecture.

It iteratively refines the illumination and reflectance components through multiple optimization stages.

The documented optimization process includes:

P-subproblem
Q-subproblem
L-subproblem
R-subproblem

These stages progressively improve image lighting and clarity.

3. Illumination Adjustment Module

The illumination adjustment module controls the illumination level of the enhanced image.

It allows the enhancement level/brightness to be adjusted according to the required output.

4. Final Reconstruction

The refined reflectance and illumination components are combined to generate the final enhanced image.

The expected output provides:

Improved visibility
Better contrast
Reduced noise
Preserved details
Improved color fidelity
