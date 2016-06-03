This github consists of multiple directories:

1. `profiles` directories contain all code used to import soil profile data and merge to a single standard. 
2. `grids` directories contain all code used to prepare covariates, fit models and generate predictions.

Note: **not all input and output data is available via this github** as this would have exceed capacity of this repository (the total size of all data is about several Terra Bytes). This github, however, contains all (R) code used to prepare all maps and generate predictions. To access point data contains the repository maintainers or visit [WoSIS](http://www.isric.org/data/wosis) homepage.

The general modelling framework is summarized in the scheme below:

![General SoilGrids modelling scheme.](https://raw.githubusercontent.com/ISRICWorldSoil/SoilGrids250m/master/grids/models/Fig_statmodels.png)

## Profiles directories
Profiles directories document all processing steps required to import, standardize and merge all soil properties and soil observations into a single compilation of soil ground-observation data. For example [LUCAS](https://github.com/ISRICWorldSoil/SoilGrids250m/tree/master/profiles/LUCAS) documents all processing steps required to translate LUCAS soil DB (about 22,000 points) into a standard format used within the GSIF framework. Via this repository you can not access the original input data. Instead, please refer to the ISRIC's [WoSIS](http://www.isric.org/data/wosis) data service.

## Grids directories
Grids directories contain code used to prepare covariates e.g. [MOD10A2](https://github.com/ISRICWorldSoil/SoilGrids250m/tree/master/grids/MOD10A2) describes all processing required to prepare global compilation of long-term mean monthly estimates of 8-Day snow cover at 500 m spatial resolution, [EcoTapestry](https://github.com/ISRICWorldSoil/SoilGrids250m/blob/master/grids/EcoTapestry/ecoTapestry.R) describes all steps required to prepare lithological and landform maps of the world. Inside each R script data sources and majority of processing have been documented via the comments.

All model fitting and prediction of soil properties have been documented in the [models](https://github.com/ISRICWorldSoil/SoilGrids250m/tree/master/grids/models) folder. This folder contains also number of specific functions built only for the purpose of SoilGrids:
* [covsSoilGrids250m.R](https://github.com/ISRICWorldSoil/SoilGrids250m/blob/master/grids/models/covsSoilGrids250m.R): documents all processing step run to tile all covariates to the Equi7 global grid (using 1x1 degree tiles world land mask can be split in about 16,000 tiles),
* [extract.equi7t3.R](https://github.com/ISRICWorldSoil/SoilGrids250m/blob/master/grids/models/extract.equi7t3.R): functions to overlay and extract values of covariates at training points in parallel,
* [make.covsRDA.R](https://github.com/ISRICWorldSoil/SoilGrids250m/blob/master/grids/models/make.covsRDA.R): a function to prepare covariates as RDS files (tiles) with all gaps filled,
* [wrapper.predict_cs.R](https://github.com/ISRICWorldSoil/SoilGrids250m/blob/master/grids/models/wrapper.predict_cs.R): contains all functions used to generate spatial predictions with split objects (random forest and gradient boosting),
* [mosaick_functions.R](https://github.com/ISRICWorldSoil/SoilGrids250m/blob/master/grids/models/mosaick_functions.R) contains all functions used to generate global mosaicks using Equi7 grid tiles,

In the corresponding sub-directories, you can also find complete processing workflows used to fit models and generate predictions for:
* [List of numerical soil profiles](https://github.com/ISRICWorldSoil/SoilGrids250m/tree/master/grids/models/SPROPS),
* [Soil depth to bedrock variables](https://github.com/ISRICWorldSoil/SoilGrids250m/tree/master/grids/models/BDR),
* [Soil types based on the WRB classification](https://github.com/ISRICWorldSoil/SoilGrids250m/tree/master/grids/models/TAXNWRB),
* [Soil types based on the USDA classification](https://github.com/ISRICWorldSoil/SoilGrids250m/tree/master/grids/models/TAXOUSDA),