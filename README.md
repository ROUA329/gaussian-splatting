# 🌊 Marine Snow and 3D Reconstruction using Gaussian Splatting

**Marine snow detection and removal · Kwajalein wreck**

---

## 📌 Context

3D reconstruction of the seabed is used for exploration, archaeology, and ecosystem monitoring. **3D Gaussian Splatting (3DGS)** produces high-quality real-time renderings from camera poses estimated by **COLMAP**.

Problem: **marine snow** (suspended particles) creates false keypoints, distorts camera poses, and degrades the rendering quality.

> **Research question:** Can marine snow be detected and removed to recover a reconstruction close to the one obtained without snow?

## 📦 Data

- **KWAJ** sequence from the **Abyssal** dataset (Zenodo): 1294 images of an F4U-1 Corsair aircraft wreck near Kwajalein Atoll.
- **Synthetic marine snow** (sharp flakes and blurred spots) added to the 1294 images. The generator is **deterministic**: the snow in each image is known (ground truth), making it possible to measure detection precision and recall.

## 🧪 Methodology

Three conditions on the same scene:

| Condition | Description |
|---|---|
| **Snow-free** | COLMAP + 3DGS on clean images (high-quality reference) |
| **With snow** | Synthetic snow, same pipeline without processing (low-quality reference) |
| **Hybrid** | Snow detection + inpainting, followed by the complete pipeline |

Detection tuning on 20 images, model selection on 400 images, and final application to all 1294 images.

**Evaluation:** each test rendering (1 image out of 8) is compared with the clean image using PSNR (↑), SSIM (↑), and LPIPS (↓).

## ⚙️ Method

### Marine Snow Detection

1. **Minimum channel** `min(B, G, R)`: a snowflake brightens all three channels.
2. **Two-scale white top-hat**: kernels of 9 px (sharp flakes) and 41 px (blurred spots).
3. **Adaptive per-image threshold**: `median + nσ · 1.4826 · MAD`, with `nσ = 5`.
4. **Shape filters**: area, fill ratio (0.5), elongation (2.5).
5. **5 px dilation** to cover the halo.

Then **Telea inpainting** (radius 2 px): each masked pixel is filled using its neighboring pixels.

### Hybrid Pipeline

```text
Snowy Images + D8 Masks                 Inpainted Images (Telea, radius 2 px)
            │                                        │
         COLMAP                                Undistortion
   (SIFT ignores the snow)                 using COLMAP poses
            │                                        │
   Camera Poses  ──────────────────────────────────► │
                                                     ▼
                                       3DGS Training (30,000 iterations)
```

**COLMAP never sees the inpainted images; 3DGS never sees the snow.**

## 📊 Results

### Detection Tuning (20 images)

| Configuration | Precision | Recall | F1 | Mask |
|---|---|---|---|---|
| **D8 strict shape (selected)** | 0.588 | 0.768 | 0.649 | 11.3% |
| D0 baseline | 0.501 | 0.809 | 0.595 | 15.3% |
| D1 strict | 0.655 | 0.619 | 0.550 | 5.4% |
| D2 permissive | 0.346 | 0.888 | 0.491 | 28.9% |

Shape filters are the most effective factor: F1 increases from 0.595 to 0.649, while the mask coverage decreases from 15.3% to 11.3% of the image.

### Model Selection (400 images)

| Variant | Registered Images | PSNR | SSIM | LPIPS |
|---|---|---|---|---|
| Combined | 279 | 22.85 | 0.740 | 0.405 |
| Mask only | 322 | 22.15 | 0.704 | 0.447 |
| Inpainting only | 282 | 23.02 | 0.736 | 0.414 |
| **Hybrid (selected)** | 322 | 22.69 | 0.758 | 0.401 |

The hybrid approach (poses from mask-only + training on inpainted images) achieves the best SSIM and LPIPS scores; its PSNR is −0.33 dB compared to inpainting-only (below the 0.5 dB threshold, with only one run per variant).

### Comparison of the Three Conditions (1294 images, 30,000 iterations)

| Metric | Snow-free | With snow | Hybrid |
|---|---|---|---|
| Registered Images | 1279 (98.8%) | 1002 (77.4%) | 1017 (78.6%) |
| 3D Points | 684,239 | 210,351 | 223,076 |
| Reprojection Error (px) | 0.247 | 0.292 | 0.241 |
| Gaussians | 931,910 | 702,554 | 710,396 |
| **PSNR (dB)** | 27.85 | 25.47 | **27.17** |
| **SSIM** | 0.905 | 0.806 | **0.864** |
| **LPIPS** (↓) | 0.166 | 0.243 | **0.216** |

**Key Findings:**

- Marine snow reduces the number of registered images by **22%** and decreases the 3D point cloud by a factor of **3.3**.
- The hybrid approach achieves a **+1.70 dB** PSNR improvement compared to the condition with snow.
- Percentage of the snow-induced degradation recovered by the hybrid approach: **PSNR 71%**, **SSIM 59%**, **LPIPS 35%**.
- A gap of −0.68 dB remains compared to the clean rendering.

## 🔎 Conclusion and Future Work

- Marine snow first degrades COLMAP, then the rendering quality (−2.39 dB PSNR).
- The hybrid approach's improvement may mainly come from training on snow-free images (**to be verified**).
- **Short-term:** isolate the effects of camera poses and training, and repeat the runs.
- **Future perspective:** move to real underwater videos containing marine snow: learned detection (YOLO trained on images with annotated marine snow), followed by removal using a neural-network-based inpainting model.

## 🛠️ Technologies

COLMAP · 3D Gaussian Splatting · OpenCV (top-hat, Telea inpainting) · Python · Kaggle (GPU)

## 📚 References

1. B. Kerbl, G. Kopanas, T. Leimkühler, G. Drettakis, “3D Gaussian Splatting for Real-Time Radiance Field Rendering,” *ACM Transactions on Graphics (SIGGRAPH)*, 2023.
2. J. L. Schönberger, J.-M. Frahm, “Structure-from-Motion Revisited,” *CVPR*, 2016.
3. A. Telea, “An Image Inpainting Technique Based on the Fast Marching Method,” *Journal of Graphics Tools*, 9(1), 2004.
4. H. Wang, N. Anantrasirichai, B. Seymour, “OceanXL: Large-scale Underwater 3D Gaussian Splatting via Block Partitioning and Adaptive Pruning,” *SIGGRAPH Asia*, 2026 — Abyssal dataset, Zenodo.
