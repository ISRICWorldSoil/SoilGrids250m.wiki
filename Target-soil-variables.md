SoilGrids provide predictions for the following standard soil properties and classes: 
* **ORC**: Soil organic carbon content in permilles (g/kg),
* **PHI**: Soil pH in H2O and KCl solution,
* **SND, SLT, CLY**: Sand, silt and clay (weight %),
* **BLD**: Bulk density (kg/m-cubic) of the fine earth fraction (<2mm),
* **CEC**: Cation-exchange capacity (cmol+/kg) of the fine earth fraction,
* **CRF**: Coarse fragments (volumetric %),
* **DBR**, **DBT**: Depth to bedrock (cm) and occurrence of R horizon,
* **TAXNWRB**: World Reference Base (WRB) class — 118 unique soil classes, e.g. Plinthic Acrisols, Albic Arenosols, Haplic Cambisols (Chromic), Calcic Gleysols and similar (IUSS Working Group WRB, 2006). This is about four times more classes than in the previous version of SoilGrids.
* **TAXOUSDA**: United States Department of Agriculture (USDA) Soil Taxonomy suborders — i.e. 67 soil classes (U.S. Department of Agriculture, 2014).

We generate predictions at seven standard depths for all numeric soil properties (except for depth to bedrock and soil organic carbon stock): 0 cm, 5 cm, 15 cm, 30 cm, 60 cm, 100 cm and 200 cm, as per the GlobalSoilMap specifications Arrouays et al. (2014). In vertical dimension we predict at point support i.e. exactly for given depth, while in horizontal space the predictions match the support of covariates. Bulk estimates of values for standard depth intervals, e.g. 0–5 cm, can be further derived by taking an average any pair of upper and lower absolute depths, or a weighted average from multiple depths.

Based on the soil organic carbon content, bulk density and coarse fragments we also derive soil organic carbon stock (OCS) for six standard layers or depth intervals (0–5 cm, 5 15 cm, 15–30 cm, 30–60 cm, 60–100 cm and 100–200 cm) following the standard formula.