# Urban Densification & Surface Sealing in Zürich Kreis 11 (2013–2024)

**Author:** Valentin Frank  
**Course:** SDS320 – Spatial Data Analytics (University of Zurich, Autumn 2026)

---

## Short Summary
This project quantifies impervious surface sealing and urban greening in Zürich's fast-growing Kreis 11, which contains Affoltern, Oerlikon and Seebach between 2013 and 2024. With the usage of a U-Net semantic segmentation model trained on neighbouring Kreis 9 and post-processed in QGIS, I evaluate net surface sealing changes across different municipal zoning categories.

## Research Question
How did impervious surface sealing and urban green cover change in Zürich Kreis 11 between 2013 and 2024, and how do these changes differ between existing residential zones and former industrial transformation areas?

## Data Sources
All five open geospatial datasets were projected in `EPSG:2056`:

- **Orthophotos (swisstopo):** RGB SWISSIMAGE 10 scenes from 2013 and 2024, resampled to 1.0 m resolution (Bundesamt für Landestopografie swisstopo, 2024).
- **Cadastral Land Cover (Stadt Zürich):** Official vector datasets *Amtliche Vermessungsdaten Stadt Zürich* (2013 & 2024), rasterized to 1.0 m binary ground-truth masks (`0 = impervious/sealed`, `1 = pervious/water`, `255 = NoData/outside boundaries`) and used for urban/transport area masking (Stadt Zürich, 2014, 2024).
- **Municipal Building Zones (KGK-CGC):** Harmonized vector zoning layers *Geodaten Bauzonen Schweiz* (2012 & 2022) to distinguish unchanged building zones from rezoned parcels (Konferenz der kantonalen Geoinformations- und Katasterstellen, 2022).
- **District Boundaries (Stadt Zürich):** Administrative district polygons defining Kreis 9 (training/validation) and Kreis 11 (testing) (Stadt Zürich, 2025).
- **Tree Cadaster (Grün Stadt Zürich):** Point vector layer with planting years of municipal trees to quantify lateral crown expansion (Stadt Zürich, 2026).

*Note: Large GeoTIFF rasters are excluded from this repository due to GitHub file size limits. Original datasets can be obtained via the public portals listed above, while the preprocessed 1.0 m input archive (`result_V4.zip`) is directly available on [SWITCHdrive](https://drive.switch.ch/index.php/s/smnm4858Rkk8dMj) (see How to Run).*

## Methods
1. **Preprocessing (QGIS):** Reprojection to `EPSG:2056`, resampling orthophotos to 1.0 m, and rasterizing AV polygons into binary masks.
2. **Deep Learning Segmentation (`sds320-kreis11-surface-sealing.ipynb`):**
   * Sliding-window tiling (`400 × 400 px`, `stride = 200 px`) on Kreis 9 (802 tiles, 90/10 train/validation split).
   * U-Net (`ResNet34` encoder, ImageNet weights) trained for 20 epochs with combined Cross-Entropy + Dice loss (`AdamW`, `lr = 3e-4`) and radiometric/geometric augmentations.
   * Full-raster inference on unseen Kreis 11 using overlapping tiles (`stride = 350 px`) blended with a 2D Hanning window.
3. **Post-Processing & Change Detection (QGIS):** Threshold binarization, masking to urban/transport areas (`900.22 ha`, excluding agriculture/forest such as Reckenholz), `100 m²` sieve filtering, and spatial overlay with zoning and tree canopy layers.

## Repository Structure
* `sds320-kreis11-surface-sealing.ipynb` — End-to-end PyTorch pipeline for tiling, U-Net training, validation threshold calibration, Kreis 11 inference, and GeoTIFF export.
* `README.md` — Project documentation, methodology, and data instructions.

## How to Run
1. Click the **Open in Colab** badge at the top of `sds320-kreis11-surface-sealing.ipynb` (or run locally in Jupyter with Python ≥ 3.10).
2. Install dependencies: `torch`, `segmentation-models-pytorch`, `rasterio`, `albumentations`, `numpy`.
3. Download the prepared input archive [`result_V4.zip`](https://drive.switch.ch/index.php/s/smnm4858Rkk8dMj) (containing the 1 m Kreis 9 and Kreis 11 GeoTIFFs), place it in the working directory (or upload it to the Colab session), and run all cells from top to bottom.

## Key Results
* **Model Generalization (Kreis 11):** Strong agreement with the official cadaster (`F1 = 0.895`, `IoU = 0.809`).
* **Net Surface Change:** Across the `900.22 ha` urban area, `36.11 ha` of new sealing was outweighed by `41.06 ha` of greening (`+4.95 ha` net green gain; `+1.81 ha` after accounting for `3.14 ha` of expanding tree canopy overhang).
* **Zoning Contrast:** Traditional residential zones lost green cover (`21.72 ha` new sealing), whereas former industrial zones rezoned into mixed-use quarters (Neu-Oerlikon / Leutschenbach) recorded a net green gain (`+5.59 ha`).

## Limitations
* RGB orthophotos cannot distinguish tree canopy overhang from permeable ground underneath without auxiliary LiDAR/tree-cadaster data.
* Slight variations in seasonal lighting and shadows between 2013 and 2024 flights can introduce minor pixel-level uncertainty.

## AI Use Declaration
AI tools (ChatGPT / Gemini) assisted in structuring and refactoring the PyTorch training and inference pipeline (sliding-window tiling, Hanning blending, relative pathlib paths), debugging raster dimension mismatches, and refining the structure and English phrasing of the presentation, report, and repository documentation. All data processing, model training runs, GIS post-processing steps, spatial intersections, and result verifications were executed and validated independently by the author. All AI-assisted content was critically reviewed, and I take full responsibility for the final work.
