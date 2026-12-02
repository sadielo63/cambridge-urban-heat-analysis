# Cambridge Urban Heat & Pedestrian Accessibility Analysis

**Project Status:** In Development

### Project Overview

This project investigates the relationship between urban heat exposure, tree canopy coverage, and pedestrian accessibility in Cambridge, Massachusetts.

Using Landsat-derived land surface temperature, urban tree canopy data, and pedestrian infrastructure datasets, this research explores how environmental conditions vary across urban spaces and how they may influence pedestrian heat exposure.

The project combines remote sensing, spatial statistics, and transportation network analysis to explore opportunities for more heat-aware urban accessibility planning.

## Research Objectives

- Examine spatial patterns of land surface temperature across the study area.
- Evaluate the relationship between tree canopy coverage and land surface temperature.
- Incorporate pedestrian infrastructure into a spatial network analysis.
- Explore alternative pedestrian routing strategies that account for environmental conditions.

## Study Area

The study area covers approximately 3.32 km² in Cambridge, Massachusetts.

## Data Sources

| Dataset | Description |
|---|---|
| Landsat imagery | Land surface temperature estimation |
| Urban tree canopy | Existing tree canopy coverage |
| Sidewalk centerlines | Pedestrian infrastructure |
| Street trees | Urban vegetation distribution |
| 3D buildings and topography | Urban form and environmental context |

## Methodology

### 1. Remote Sensing & Land Surface Temperature

Processed Landsat imagery from June 25, 2024, to derive land surface temperature estimates across the study area.

### 2. Tree Canopy Analysis

Integrated urban tree canopy data and calculated the proportion of the study area covered by tree canopy.

### 3. Spatial Statistical Analysis

Explored the relationship between tree canopy coverage and land surface temperature using spatial summaries and linear regression.

### 4. Pedestrian Network Analysis

Integrated sidewalk infrastructure into a pedestrian transportation network using OpenStreetMap and the R package `r5r`.

Future analysis will explore how environmental indicators, including land surface temperature and tree canopy coverage, can be incorporated into pedestrian routing costs.

## Preliminary Results

Initial analysis identified:

- **Study area:** 3.32 km²
- **Tree canopy coverage:** 27.73%
- **Mean land surface temperature:** 42.90°C
- **Minimum land surface temperature:** 30.56°C
- **Maximum land surface temperature:** 51.32°C

A preliminary linear regression examining the relationship between canopy percentage and mean land surface temperature produced an R² of approximately 0.072.

These results are preliminary and do not establish a causal relationship between tree canopy and surface temperature.

## Technical Skills & Tools

**Programming & Analysis**
- R
- Spatial statistics
- Linear regression
- Data visualization

**GIS & Remote Sensing**
- ArcGIS Pro
- Landsat
- Raster analysis
- Spatial data processing
- Tree canopy analysis

**Network Analysis**
- r5r
- OpenStreetMap
- Pedestrian accessibility modeling

## Repository Structure

```text
cambridge-urban-heat-analysis/
├── README.md
├── data/
├── scripts/
├── figures/
├── outputs/
└── documentation/
```

## Project Status & Future Development

This project is currently in development.

Next steps include completing pedestrian network construction, incorporating environmental variables into network segments, and evaluating alternative routing scenarios based on estimated heat exposure and tree canopy coverage.

---

*An independent geospatial research project exploring the intersection of urban climate, environmental data science, and pedestrian accessibility.*
