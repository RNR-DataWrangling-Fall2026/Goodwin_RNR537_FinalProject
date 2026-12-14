# Goodwin_RNR537_FinalProject

## Summary

This repository is for my final project in RNR537 Fall 2026 which includes code for analyzing single-species occupancy in Guadalupe Canyon, Arizona/New Mexico.

## Dataset

Animal habitat use data includes camera trap data from Guadalupe Canyon, Arizona and New Mexico that was collected between 2020 and 2025. A total of 40 camera sites were spaced approximately 2.5 km apart and intentionally placed in riparian and upland vegetation communities. The study site covers an area of approximately 25,600 acres and spans land managed by the Bureau of Land Management, U.S. Forest Service, and private ownership. Environmental covariates included in this occupancy model are seasonal vegetation productivity (NDVI), topographic position index (TPI), deer detection frequency, and land cover type (riparian vs. upland)

## Structure

This project contains the following folders:

1.  code –\> contains qmd files for the final project proposal and final project
2.  data_raw –\> contains csv files for puma encounter history, deer detection frequency, camera sites, and DEM and NDVI rasters
3.  data_clean –\> contains the final csv files for camera site covariate data, the merged DEM raster for the study site, and calculated NDVI raster.
4.  plots –\> contains plots generated with this code, including the scale of effect for NDVI and TPI
5.  README.md -\> contains information regarding the research project, data used, file structure, and content covered

| Week | Line appearances | Content used |
|----------------------|----------------------|-----------------------------|
| 2: Intro to R | lines 225 - 234 | sum() and mean() |
| 3: Data tables | line 185, 243, 290, 311 | select(), mutate(), filter() |
| 4: Groups and joins | line 178 | inner_join() |
| 5: Data visualization | lines 320 - 344 | ggplot() |
| 6: Tidy data | line 242 | pivot_longer() |
| 7: Strings | line 249 | str_remove() and dates |
| 9: Reproducibility | line 95 | relative file paths; getwd() |
| 10: Version Control |  |  |
| 11: Functions | line 111 | function() |
| 12: Making Choices | line 207 | if/else statements |
| 13: Iteration | lines 69 - 89, 130 - 146, 199, 207 - 220, 281 - 287, 302 - 307, | for loops |
