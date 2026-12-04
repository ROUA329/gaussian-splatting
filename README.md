# 🌊 Neige marine et reconstruction 3D par Gaussian Splatting

**Détection et suppression de la neige marine · épave de Kwajalein**

---

## 📌 Contexte

La reconstruction 3D des fonds marins sert à l'exploration, à l'archéologie et au suivi des écosystèmes. Le **3D Gaussian Splatting (3DGS)** produit des rendus de haute qualité en temps réel, à partir des poses de caméras estimées par **COLMAP**.

Problème : la **neige marine** (particules en suspension) crée de faux points d'intérêt, fausse les poses et dégrade le rendu.

> **Question de recherche :** peut-on détecter et supprimer la neige pour retrouver une reconstruction proche de celle obtenue sans neige ?

## 📦 Données

- Séquence **KWAJ** du dataset **Abyssal** (Zenodo) : 1294 images de l'épave d'un avion F4U-1 Corsair, près de l'atoll de Kwajalein.
- Neige marine **synthétique** (flocons nets et taches floues) ajoutée aux 1294 images. Le générateur est **déterministe** : la neige de chaque image est connue (vérité terrain), ce qui permet de mesurer la précision et le rappel de la détection.

## 🧪 Démarche

Trois conditions sur la même scène :

| Condition | Description |
|---|---|
| **Sans neige** | COLMAP + 3DGS sur les images propres (référence haute) |
| **Avec neige** | Neige synthétique, même pipeline sans traitement (référence basse) |
| **Hybride** | Détection + inpainting de la neige, puis pipeline complet |

Réglage de la détection sur 20 images, choix du modèle sur 400 images, application finale aux 1294 images.

**Évaluation :** chaque rendu de test (1 image sur 8) est comparé à l'image propre avec PSNR (↑), SSIM (↑) et LPIPS (↓).

## ⚙️ Méthode

### Détection de la neige

1. **Canal minimum** `min(B, G, R)` : un flocon éclaircit les trois canaux.
2. **Top-hat blanc à deux échelles** : noyaux de 9 px (flocons nets) et 41 px (taches floues).
3. **Seuil adaptatif par image** : `médiane + nσ · 1,4826 · MAD`, avec `nσ = 5`.
4. **Filtres de forme** : aire, remplissage (0,5), allongement (2,5).
5. **Dilatation de 5 px** pour couvrir le halo.

Puis **inpainting de Telea** (rayon 2 px) : chaque pixel masqué est rempli à partir de ses voisins.

### Pipeline hybride

```
Images neigeuses + masques D8          Images inpaintées (Telea, rayon 2 px)
            │                                        │
         COLMAP                                Undistortion
   (SIFT ignore la neige)                  avec les poses COLMAP
            │                                        │
   Poses des caméras  ─────────────────────────────► │
                                                     ▼
                                       Entraînement 3DGS (30 000 itérations)
```

**COLMAP ne voit jamais les images inpaintées ; 3DGS ne voit jamais la neige.**

## 📊 Résultats

### Réglage de la détection (20 images)

| Configuration | Précision | Rappel | F1 | Masque |
|---|---|---|---|---|
| **D8 forme stricte (retenue)** | 0,588 | 0,768 | 0,649 | 11,3 % |
| D0 base | 0,501 | 0,809 | 0,595 | 15,3 % |
| D1 strict | 0,655 | 0,619 | 0,550 | 5,4 % |
| D2 permissif | 0,346 | 0,888 | 0,491 | 28,9 % |

Les filtres de forme sont le levier le plus efficace : F1 de 0,595 à 0,649 et masque de 15,3 % à 11,3 % de l'image.

### Choix du modèle (400 images)

| Variante | Recalées | PSNR | SSIM | LPIPS |
|---|---|---|---|---|
| Combiné | 279 | 22,85 | 0,740 | 0,405 |
| Masque seul | 322 | 22,15 | 0,704 | 0,447 |
| Inpainting seul | 282 | 23,02 | 0,736 | 0,414 |
| **Hybride (retenu)** | 322 | 22,69 | 0,758 | 0,401 |

L'hybride (poses du masque seul + entraînement sur images inpaintées) obtient les meilleurs SSIM et LPIPS ; son PSNR est à −0,33 dB de l'inpainting seul (sous le seuil de 0,5 dB, un seul run par variante).

### Comparaison des trois conditions (1294 images, 30 000 itérations)

| Mesure | Sans neige | Avec neige | Hybride |
|---|---|---|---|
| Images recalées | 1279 (98,8 %) | 1002 (77,4 %) | 1017 (78,6 %) |
| Points 3D | 684 239 | 210 351 | 223 076 |
| Reprojection (px) | 0,247 | 0,292 | 0,241 |
| Gaussiennes | 931 910 | 702 554 | 710 396 |
| **PSNR (dB)** | 27,85 | 25,47 | **27,17** |
| **SSIM** | 0,905 | 0,806 | **0,864** |
| **LPIPS** (↓) | 0,166 | 0,243 | **0,216** |

**Points clés :**

- La neige fait chuter les images recalées de **22 %** et divise le nuage de points 3D par **3,3**.
- L'hybride gagne **+1,70 dB** de PSNR par rapport à la condition avec neige.
- Part de la perte due à la neige récupérée par l'hybride : **PSNR 71 %**, **SSIM 59 %**, **LPIPS 35 %**.
- Il reste −0,68 dB face au rendu propre.

## 🔎 Conclusion et perspectives

- La neige dégrade d'abord COLMAP, puis le rendu (−2,39 dB de PSNR).
- Le gain de l'hybride viendrait surtout de l'entraînement sur des images sans neige (**à vérifier**).
- **Court terme :** isoler l'effet des poses et celui de l'entraînement, répéter les runs.
- **Perspective :** passer à de vraies vidéos sous-marines avec neige : détection apprise (YOLO entraîné sur des images où la neige est annotée), puis suppression par un réseau de neurones d'inpainting.

## 🛠️ Technologies

COLMAP · 3D Gaussian Splatting · OpenCV (top-hat, inpainting de Telea) · Python · Kaggle (GPU)


## 📚 Références

1. B. Kerbl, G. Kopanas, T. Leimkühler, G. Drettakis, « 3D Gaussian Splatting for Real-Time Radiance Field Rendering », *ACM Transactions on Graphics (SIGGRAPH)*, 2023.
2. J. L. Schönberger, J.-M. Frahm, « Structure-from-Motion Revisited », *CVPR*, 2016.
3. A. Telea, « An Image Inpainting Technique Based on the Fast Marching Method », *Journal of Graphics Tools*, 9(1), 2004.
4. H. Wang, N. Anantrasirichai, B. Seymour, « OceanXL: Large-scale Underwater 3D Gaussian Splatting via Block Partitioning and Adaptive Pruning », *SIGGRAPH Asia*, 2026 — dataset Abyssal, Zenodo.
