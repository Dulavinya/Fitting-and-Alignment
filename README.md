# Fitting and Alignment

A computer vision project that brings together classic geometric vision techniques — from local feature detection to global image registration — into a unified workflow.  
It demonstrates how fundamental concepts like scale-space filtering, RANSAC model estimation, and homography-based alignment can be implemented and visualized end-to-end in Python.

---

## Overview

This project combines **low-level visual processing** with **high-level geometric reasoning** to explore how images can be interpreted, aligned, and transformed through mathematics and optimization.

It consists of four integrated pipelines:
1. **Blob Detection (LoG):**  
   Implements multi-scale Laplacian of Gaussian filters to detect circular regions of interest in natural images.  
   Each scale corresponds to a different σ value, enabling detection of objects of varying sizes.  
   The detector locates local extrema across both spatial and scale dimensions, estimating blob centers and radii via \( r = \sqrt{2}\sigma \).  
   This pipeline showcases scale-space theory and its role in robust feature extraction.
![blob](https://github.com/user-attachments/assets/d7997d82-0f72-4560-8001-2bc8025ae793)
jpg)
2. **Robust Model Fitting (RANSAC):**  
   Implements custom RANSAC algorithms for fitting both **line** and **circle** models to noisy data.  
   - **Line fitting:** Uses two-point minimal samples and normal distance as the error metric.  
   - **Circle fitting:** Uses three-point minimal samples and radial distance as the error metric.  
   Iterative consensus maximization rejects outliers and estimates the best-fitting parameters for both shapes.  
   Results illustrate the importance of model order and sampling strategy for geometric stability.
![Ransac](https://github.com/user-attachments/assets/4eac28a5-901e-4ba1-b1ff-8b6051519528)

3. **Planar Homography and Image Projection:**  
   Estimates a 3×3 homography matrix \( \mathbf{H} \) between two planes and applies it for realistic image overlay.  
   A secondary image (e.g., a flag or logo) is perspective-warped and alpha-blended onto a planar surface (e.g., a wall or screen) in a background scene.  
   This demonstrates how projective transformations can map one view into another while preserving perspective consistency.
![homo1](https://github.com/user-attachments/assets/9d413573-d59a-48ef-bbff-12ff28477d46)
![homo2](https://github.com/user-attachments/assets/afffc09d-0ce6-41c5-987a-3cd854befdcb)

4. **Panoramic Image Stitching:**  
   Uses **SIFT feature detection**, **FLANN-based matching**, and **RANSAC-based homography estimation** to combine overlapping images into a single seamless panorama.  
   The system filters matches using Lowe’s ratio test, computes homography using custom RANSAC, refines it using DLT, and finally warps one image into another.  
   The blending step merges overlapping regions smoothly, producing a continuous panoramic scene.  
   The estimated \( \mathbf{H} \) matrix was found to be numerically consistent with provided ground-truth data, confirming implementation accuracy.
![stitchedimg](https://github.com/user-attachments/assets/0416b348-a662-4015-bb7d-fe1367d1d39f)

---

## Key Concepts

- **Scale-space filtering:** multi-resolution feature detection using LoG  
- **Consensus-based estimation:** RANSAC with inlier threshold tuning  
- **Projective geometry:** homography estimation and 2D-to-2D mapping  
- **Image blending:** weighted averaging for seamless visual transitions  
- **Feature matching:** SIFT descriptors and FLANN nearest-neighbor search  

Each pipeline is implemented from scratch using Python and OpenCV, emphasizing readability, reproducibility, and mathematical clarity.

---

## Tech Stack

- **Language:** Python 3.9+  
- **Core Libraries:** `opencv-python`, `numpy`, `matplotlib`  
- **Visualization:** Matplotlib-based 2D plotting for feature overlays and stitched panoramas  


