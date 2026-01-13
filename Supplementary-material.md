# Table S1: NEREA Pipeline Parameters Used for Each Dataset*

| Parameter Category | Parameter | REAVER dataset | AngioCells dataset | PAH images | HGPS images |
|-------------------|-----------|----------------|-------------------|------------|-------------|
| **Border detection** | Border detection algorithm | Otsu threshold | Automatic Canny Threshold | Automatic Canny Threshold | Quadruple Gabor |
| | Sensitivity | N/A | 90 | 95 | N/A |
| | Gap closing size (px) | 17 | 32 | 40 | 30 |
| **Delimit area** | Intelligent mask | No | No | Yes | Yes |
| | Intelligent mask sensitivity | N/A | N/A | 2 | 6 |
| | Erosion iterations | 0 | 5 | 5 | 5 |
| **Image Enhancement** | Invert image | No | No | No | Yes |
| | Denoise level | 12 | 12 | 15 | 5 |
| | Enhancement level | 11 | 15 | 15 | 5 |
| | Background noise removal | No | Yes | Yes | Yes |
| | Sensitivity | N/A | 90 | 90 | 90 |
| **Results generation** | Min blob size (px) | 500 | 1000 | 500 | 350 |
| | Pixel to uM ratio (uM) | 1 | 1 | 1 | 1 |
| | Skeleton Prune Max length (px) | 50 | 50 | 40 | 40 |
| | Skeleton Tip Connection Threshold (px) | 0 | 0 | 75 | 75 |
| | Sort segment | Yes | Yes | Yes | Yes |
| **Styles** | Size branches (px) | 5 | 5 | 5 | 5 |
| | Size Branching points (px) | 10 | 10 | 10 | 10 |

*Processed on Windows 11, Intel i9-12900HK processor, 64 GB RAM, no GPU utilization