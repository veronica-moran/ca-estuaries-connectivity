
# Plenty of Fish in the Sea... But What About Estuaries?

![Goleta Slough. Source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Goleta_Slough_and_Beach.jpg)](reports/images/slough.jpg)

## Purpose

This repository contains an analysis of fish species richness in California estuaries. It explores whether estuary mouth connectivity is associated with species richness in perennially open and temporarily closed estuaries using a Poisson generalized linear model (GLM).

## Data

**Data Access**

Fish survey data were obtained from the [Southern California Coastal Water Research Project (SCCWRP) Data Portal](https://dataportal.sccwrp.org/) through the [California Estuarine Marine Protected Area (EMPA) Monitoring Program](https://empa-sccwrp.hub.arcgis.com/).

**Data Organization**

The analysis uses fish abundance, seine haul, and estuary spatial data.

```r
├── ca-estuaries-connectivity
├── .gitignore
├── README.md
├── data/                  # Ignored by Git
│   ├── fish_abundance.csv
│   ├── fish_seines.csv
│   └── spatial_empa_all_sites/
└── reports/
    ├── estuary-connectivity-analysis.qmd
    └── images/
        └── slough.jpg                  
```

**Libraries**

```r
library(tidyverse)
library(sf)
library(tmap)
library(here)
library(gt)
library(vegan)
library(patchwork)
library(broom)
```

**Project Variables**

- Fish species richness (`richness`): Number of unique fish species recorded per sampling event.
- Estuary mouth connectivity (`estuary_type`): Perennially Open or Temporarily Closed.
- Region (`region`): Central, North, South.
- Estuary class (`estuary_class`): Embayment, Lagoonal, Riverine.
- Sampling effort (`effort`): Number of beach-seine hauls per sampling event.
- Estuary area (`area_km2`): Area in square kilometers.

**Data Cleaning**

Fish abundance and seine haul datasets were cleaned and joined using site ID and sampling date. Only beach-seine surveys were included, and observations without species-level identification were excluded. Estuary polygons were reprojected to California Albers (EPSG:3310) to calculate area. Species richness was calculated for each sampling event, including events with zero richness. The final analysis included 240 sampling events across 27 estuaries.

## Author

Veronica Moran

Master of Environmental Data Science (MEDS), UC Santa Barbara

### References

1. Maciel, E. B., Jovem-Azevêdo, D., Lima, C. S. da S., & Pessanha, A. L. M. (2024). Multiple habitats drive the functional diversity of fish assemblages in a tropical estuary. Marine Environmental Research, 195, 106379. https://doi.org/10.1016/j.marenvres.2024.106379

2. James, A., et al. (2026). Functionally rich fish assemblages support greater rates of multiple ecological functions in seagrass meadows. Ecology and Evolution, 16(2). https://pmc.ncbi.nlm.nih.gov/articles/PMC12856372/

3. Vasconcelos, R. P., Henriques, S., França, S., Pasquaud, S., Cardoso, I., Laborde, M., & Cabral, H. N. (2015). Global patterns and predictors of fish species richness in estuaries. Journal of Animal Ecology, 84(5), 1331–1341. https://doi.org/10.1111/1365-2656.12372

4. Clark, R. P., & O’Connor, K. M. (2019). A systematic survey of bar-built estuaries along the California coast. Estuarine, Coastal and Shelf Science, 226, 106285. https://doi.org/10.1016/j.ecss.2019.106285

5. Southern California Coastal Water Research Project. (n.d.). EMPA monitoring. https://empa-sccwrp.hub.arcgis.com/

6. Southern California Coastal Water Research Project. (n.d.). SCCWRP data portal. https://dataportal.sccwrp.org/

7. Azovsky, A. I. (2011). Species–area and species–sampling effort relationships: Disentangling the effects. Ecography, 34(1), 18–30. https://doi.org/10.1111/j.1600-0587.2010.06288.x

8. Bastazini, V. (2024). Visualizing power models in species-area relationships using R Shiny: An interactive educational tool. R-bloggers. https://www.r-bloggers.com/2024/04/visualizing-power-models-in-species-area-relationships-using-r-shiny-an-interactive-educational-tool/sconcelos et al. (2015). [Global patterns and predictors of fish species richness in estuaries](https://doi.org/10.1111/1365-2656.12372).

9. Social Science Computing Cooperative. (n.d.). 4.4 Variable selection functions. University of Wisconsin–Madison. https://ssc.wisc.edu/sscc/pubs/R_intro/book/4-4-variable-selection-functions.html

### Resources

Fish survey data were obtained from the [Southern California Coastal Water Research Project (SCCWRP) Data Portal](https://dataportal.sccwrp.org/) through the [California Estuarine Marine Protected Area (EMPA) Monitoring Program](https://empa-sccwrp.hub.arcgis.com/).

University of California, Santa Barbara. (2026). EDS 222: Statistics for Environmental Data Science (Fall 2026). Master of Environmental Data Science (MEDS). https://eds-222-stats-f26.github.io/

### Immage Attribution

Image: [Goleta Slough and Beach](https://commons.wikimedia.org/wiki/File:Goleta_Slough_and_Beach.jpg) by Damian Gadal, licensed under [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/), via Wikimedia Commons.

