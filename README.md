# Fish Species Richness in California Estuaries

## Purpose

This repository contains a statistical analysis examining whether estuary mouth connectivity is associated with fish species richness in perennially open and temporarily closed estuaries along the California coast.

## Data

### Data Access

Fish survey and sampling data were obtained from the [Southern California Coastal Water Research Project (SCCWRP) Data Portal](https://www.sccwrp.org/).

The analysis includes beach-seine sampling data from 27 California estuaries.

## Methods

A Poisson generalized linear model (GLM) was used to examine the association between estuary type and species richness while accounting for region, estuary class, sampling effort, and estuary area.

## Libraries

- tidyverse
- sf
- tmap
- here
- gt
- vegan
- patchwork
- broom

## Author

Veronica Moran

Master of Environmental Data Science (MEDS), UC Santa Barbara

## References

Southern California Coastal Water Research Project (SCCWRP). California Estuary Marine Protected Area (EMPA) Data Portal.