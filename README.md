# WebGIS Spectral Indices – Banyuwangi Regency

## Overview

This project is an interactive WebGIS application developed
using R Shiny and Leaflet to visualize and analyze Sentinel-2
satellite imagery in Banyuwangi Regency, East Java, Indonesia.

The application integrates remote sensing, spatial analysis,
and interactive data visualization.

## Features

- Interactive spatial visualization
- Multiple basemap options
- Administrative boundaries
- Land cover classification
- Spectral index visualization and classification
- Interactive zonal statistics
- Subdistrict ranking and comparison
- CSV data export

## Spectral Indices

| Index | Application |
|-------|-------------|
| NDVI | Vegetation analysis |
| NDBI | Built-up area analysis |
| NDWI | Surface water detection |
| NDCI | Cloud detection proxy |

## Technologies

- R Programming
- R Shiny
- Shinydashboard
- Leaflet
- Terra
- Simple Features (sf)
- Plotly
- DT

## Project Files

| File | Description |
|------|-------------|
| app.R | Main WebGIS application |
| pengolahan.R | Satellite imagery processing |
| INSTALL_PACKAGES.R | Package installation |

## How to Run

1. Download this repository.
2. Prepare the required spatial datasets.
3. Open RStudio.
4. Run INSTALL_PACKAGES.R.
5. Open app.R.
6. Click Run App.
