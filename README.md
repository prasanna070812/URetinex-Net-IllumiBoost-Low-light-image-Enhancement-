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

## 🧠 How It Works

```text
                 Low-Light Image
                        │
                        ▼
              ┌───────────────────┐
              │ Image Decomposition│
              └─────────┬─────────┘
                        │
                 ┌──────┴──────┐
                 ▼             ▼
          Reflectance (R)  Illumination (L)
                 │             │
                 └──────┬──────┘
                        ▼
              ┌───────────────────┐
              │ Deep Unfolding    │
              │ Optimization      │
              └─────────┬─────────┘
                        │
                        ▼
              Illumination Adjustment
                        │
                        ▼
                 Enhanced Image
