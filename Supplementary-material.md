# Supplementary Material

## Table S1: NEREA Pipeline Parameters Used for Each Dataset*

| Parameter | REAVER Dataset | AngioCells Dataset | PAH Images | HGPS Images |
| :--- | :--- | :--- | :--- | :--- |
| **Border Detection** | | | | |
| Border detection algorithm | Otsu threshold | Automatic Canny Threshold | Automatic Canny Threshold | Quadruple Gabor |
| Sensitivity | N/A | 90 | 95 | N/A |
| Gap closing size (px) | 17 | 32 | 40 | 30 |
| **Delimit Area** | | | | |
| Intelligent mask | No | No | Yes | Yes |
| Intelligent mask sensitivity | N/A | N/A | 2 | 6 |
| Erosion iterations | 0 | 5 | 5 | 5 |
| **Image Enhancement** | | | | |
| Invert image | No | No | No | Yes |
| Denoise level | 12 | 12 | 15 | 5 |
| Enhancement level | 11 | 15 | 15 | 5 |
| Background noise removal | No | Yes | Yes | Yes |
| Sensitivity | N/A | 90 | 90 | 90 |
| **Results Generation** | | | | |
| Min blob size (px) | 500 | 1000 | 500 | 350 |
| Pixel to µM ratio (µM) | 1 | 1 | 1 | 1 |
| Skeleton Prune Max length (px) | 50 | 50 | 40 | 40 |
| Skeleton Tip Connection Threshold (px) | 0 | 0 | 75 | 75 |
| Sort segment | Yes | Yes | Yes | Yes |
| **Styles** | | | | |
| Size branches (px) | 5 | 5 | 5 | 5 |
| Size Branching points (px) | 10 | 10 | 10 | 10 |

*Processed on Windows 11, Intel i9-12900HK processor, 64 GB RAM, no GPU utilization

---

## Tables S2: Optimized Parameters for Each Software for Analysis of REAVER Dataset*

### S2-1. AutoTube
| Parameter | Value |
| :--- | :--- |
| **Microscope settings** | |
| Pixel size | 1 |
| **Pre-processing** | |
| Input color channel | Green |
| Adjust intensity | Autocontrast |
| Correct illumination | ✓ |
| Illumination size | 51 |
| Correct noise | BM3D |
| **Tube detection** | |
| Detect finer tubes | No |
| Highlight tubes | No |
| Tube size | N/A |
| Remove small regions | Yes |
| % of img size | 0.01 |
| Fill holes | Yes |
| Hole size | 1000 |
| Threshold | MultiOtsu |
| **Manual correlation** | |
| Brush size | 15 |
| **Tube analysis** | |
| Compute tube envelope | No |
| Remove short ramifications | Yes |
| Spur length | 15 |
| Merge branches spatially | Yes |
| Spatial distance | 10 |

### S2-2. Angiogenesis Analyzer
| Parameter | Value |
| :--- | :--- |
| **Settings** | |
| Show maps of elements | No |
| Show loops | No |
| Show segments | Yes |
| Remove small master segments | Yes |
| Show nodes and junctions | Yes |
| Show meshes | Yes |
| Analyze master tree | Yes |
| Suppress isolated elements | No |
| Show extremities | Yes |
| Show branches | Yes |
| Show master segments | Yes |
| Show suppressed isolated elements | Yes |
| Min object size | 10 |
| Min branch size | 25 |
| Artifactual loop size | 850 |
| Isolated element size threshold | 25 |
| Master segment size threshold | 30 |
| Iteration number | 3 |
| Show iteration | 3 |

### S2-3. REAVER
| Parameter | Value |
| :--- | :--- |
| Image resolution | 1 |
| Grey threshold | 0.045 |
| **Displayed Channels** | |
| Red | Yes |
| Green | Yes |
| Blue | Yes |
| Input channel | Red |
| **Settings** | |
| Averaging Filter Size | 128 |
| Minimum Connected Component Area | 1600 |
| Wire Dilation Threshold | 0 |
| Vessel Thickness Threshold | 3 |

### S2-4. Vessel metrics

| Parameter | Value |
| :--- | :--- |
| Filter | Jerman |
| Threshold | 40 |
| Sigma 1 | 1 10 1 |
| Sigma 2 | 10 50 5 |
| Hole size | 200 |
| Ditzle size | 500 |
| Preprocess? | Yes |
| Multi Scale? | No |

*Processed on Windows 11, Intel i9-12900HK processor, 64 GB RAM, no GPU utilization

---

## Table S3: Bland-Altman Analysis of Software Agreement with Manual Quantification for REAVER Dataset Images

| Software | Mean Bias | SD of Bias | 95% LOA Lower | 95% LOA Upper | Interpretation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Vessel Length (pixels)** | | | | | |
| NEREA | 927.7 | 1135 | -1296 | 3152 | Moderate positive bias |
| REAVER | -785.3 | 825.2 | -2403 | 832 | Moderate negative bias |
| Angiog. Analyzer | 1167 | 1428 | -1631 | 3966 | Moderate positive bias |
| AutoTube | 115.9 | 1663 | -3144 | 3375 | Small bias, high variability |
| Vessel Metrics | 1558 | 3016 | -4353 | 7470 | Large positive bias, very high variability |
| **Vessel Area (pixels²)** | | | | | |
| NEREA | -6308 | 20908 | -47287 | 34671 | Moderate negative bias, high variability |
| REAVER | 4659 | 24356 | -43079 | 52397 | Moderate positive bias, very high variability |
| Angiog. Analyzer | N/A | N/A | N/A | N/A | Metric not available |
| AutoTube | 13689 | 21769 | -28979 | 56357 | Large positive bias, very high variability |
| Vessel Metrics | N/A | N/A | N/A | N/A | Metric not available |
| **Mean Diameter (pixels)** | | | | | |
| NEREA | 0.62 | 1.85 | -3.01 | 4.25 | **Smallest bias overall** |
| REAVER | 2.89 | 2.25 | -1.52 | 7.3 | Moderate positive bias |
| Angiog. Analyzer | N/A | N/A | N/A | N/A | Metric not available |
| AutoTube | 2.59 | 3.52 | -4.3 | 9.48 | Moderate positive bias, high variability |
| Vessel Metrics | -7.96 | 8.17 | -23.97 | 8.05 | Large negative bias, poor agreement |
| **Number of Branch Points** | | | | | |
| NEREA | 3.5 | 15.98 | -27.81 | 34.81 | Small bias |
| REAVER | 3.06 | 14.96 | -26.26 | 32.37 | Small bias |
| Angiog. Analyzer | 15.64 | 32.6 | -48.25 | 79.53 | Large positive bias, high variability |
| AutoTube | N/A | N/A | N/A | N/A | Metric not available |
| Vessel Metrics | N/A | N/A | N/A | N/A | Metric not available |
| **Number of Branches** | | | | | |
| NEREA | 5.86 | 19.89 | -33.12 | 44.84 | **Smallest bias, moderate variability** |
| REAVER | 31.97 | 33.89 | -34.45 | 98.4 | Moderate positive bias |
| Angiog. Analyzer | 31.39 | 50.54 | -67.68 | 130.5 | Moderate positive bias, high variability |
| AutoTube | -31.61 | 29.77 | -89.97 | 26.75 | Moderate negative bias |
| Vessel Metrics | 94.14 | 132.2 | -165 | 353.2 | Very large bias, extremely high variability |

---

## Table S4: Intraclass Correlation Coefficients for Software Reliability for REAVER Dataset Images

| Metric | NEREA (ICC) | REAVER (ICC) | Angiog. Analyzer (ICC) | AutoTube (ICC) | Vessel Metrics (ICC) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Vessel Length | 0.94 | 0.93 | 0.89 | 0.94 | 0.92 |
| Vessel Area | 0.93 | 0.9 | N/A | 0.88 | N/A |
| Mean Diameter | 0.95 | 0.9 | N/A | 0.89 | 0.69 |
| Branch Points | 0.96 | 0.95 | 0.8 | N/A | N/A |
| Number of Branches | 0.95 | 0.93 | 0.88 | 0.72 | 0.83 |

**ICC Interpretation:** <0.50 (Poor), 0.50–0.75 (Moderate), 0.75–0.90 (Good), >0.90 (Excellent)

---

## Table S5: Bland-Altman Analysis of Software Agreement with Manual Quantification for AngioCells Dataset Images

| Software | Mean Bias | SD of Bias | 95% LOA Lower | 95% LOA Upper | Interpretation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Total Branch Length** | | | | | |
| NEREA | 11,082 | 6,648 | -1,948 | 24,112 | Moderate positive bias |
| Angiog. Analyzer | 10,623 | 6,499 | -2,116 | 23,361 | Moderate positive bias |
| **Number of Branches** | | | | | |
| NEREA | 84.4 | 154.9 | -219.2 | 388 | Moderate positive bias, high variability |
| Angiog. Analyzer | 311.7 | 254.3 | -186.8 | 810.1 | Large positive bias, very high variability |
| **Number of Branch Points** | | | | | |
| NEREA | 67.2 | 85.7 | -100.8 | 235.2 | Moderate positive bias, moderate variability |
| Angiog. Analyzer | 168.6 | 139.5 | -104.8 | 442 | Large positive bias, high variability |

---

## Table S6: Intraclass Correlation Coefficients for Software Reliability for AngioCells Dataset Images

| Metric | NEREA (ICC) | Angiog. Analyzer (ICC) |
| :--- | :--- | :--- |
| Vessel Length | 0.74 | 0.77 |
| Branch Points | 0.72 | 0.58 |
| Number of Branches | 0.71 | 0.59 |

**ICC Interpretation:** <0.50 (Poor), 0.50–0.75 (Moderate), 0.75–0.90 (Good), >0.90 (Excellent)

# Reasons why software was discarded for AngioCells dataset analysis

We attempted to run AutoTube, REAVER, and Vessel Metrics on the AngioCells dataset for direct comparison, but encountered fundamental incompatibilities that precluded meaningful quantitative performance metrics. Instead, we provide qualitative evidence of these failures to highlight NEREA's unique strength in cross-modality versatility.
* **REAVER**: We tested REAVER on a random selection of AngioCells images (one from each quality category: Good, Defective, Different, Dark). Despite extensive parameter tuning, the software consistently failed to generate acceptable vascular skeletons. As shown below, REAVER mis-segmented phase-contrast structures, often detecting background areas as vasculature and failing to adapt to variable illumination.
* **Vessel Metrics**: The software showed internal processing errors (shown below) and could not complete analysis on the AngioCells images, preventing any skeleton generation.
* **AutoTube**: Even though their paper shows the analysis of tube formation, fluorescent microscopy pictures from lymphatic microvascular endothelial cells, we tested the AngioCells dataset and found fundamental incompatibilities. We used the recommended parameters in their paper for tube formation images. The software consistently misidentified cell clusters (which have similar intensity to the background) as vascular structures, as shown below. We tried tuning the parameters to improve segmentation, but the software still failed to complete skeletonization after running for over 12 hours (shown below). While AutoTube provides a manual correction tool to address such errors, this user intervention fundamentally undermines its utility for high-throughput, automated analysis, a core design goal of NEREA.

The key insight from these attempts is that these established tools are specialized for specific imaging modalities (e.g., in vivo tissue sections for REAVER/Vessel Metrics, fluorescent in vitro assays for AutoTube). They were neither designed nor validated for the variable-quality phase-contrast images in the AngioCells dataset. Generating quantitative performance metrics requires that a tool first produce a biologically plausible skeleton for comparison to manual annotation. Since these tools failed at this fundamental prerequisite, traditional agreement statistics are not applicable.
This modality-specific limitation is precisely the gap NEREA fills. Our validation demonstrates that the NEREA platform successfully analyzes both the in vivo images, for which these tools excel, and the challenging in vitro phase-contrast images that they cannot process. This cross-modality robustness, validated by our comprehensive ICC and Bland-Altman analyses where applicable, represents a core advance in our work.

## REAVER Figures

### Dark 
<img width="940" height="503" alt="image" src="https://github.com/user-attachments/assets/6845877a-3f66-46e6-99a8-d4d5923d5994" />

### Defective 
<img width="940" height="504" alt="image" src="https://github.com/user-attachments/assets/124459d6-7fe3-4991-86f7-9c0886548a1c" />

### Different 
<img width="940" height="504" alt="image" src="https://github.com/user-attachments/assets/8e4b4bb6-7465-4869-b300-5daffaefb07d" />

### Good 
<img width="940" height="504" alt="image" src="https://github.com/user-attachments/assets/c73a57a7-ffa0-4bdd-b76a-b45bfc431c59" />

## AUTOTUBE Figures

### Original paper authors optimized parameters for tube formation
<img width="940" height="505" alt="image" src="https://github.com/user-attachments/assets/0d33c9da-21ad-4fe8-8153-64fd6f391842" />

### Adjusted parameters – incomplete skeletonization
 <img width="940" height="505" alt="image" src="https://github.com/user-attachments/assets/4e93d026-c2d4-4b7f-a3d9-403a4bf876ee" />

## Vessel metrics error
<img width="940" height="361" alt="image" src="https://github.com/user-attachments/assets/8cc82961-0075-4373-b98a-211d99834c38" />

