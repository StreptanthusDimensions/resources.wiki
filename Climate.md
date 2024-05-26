## General Info

## data sources

* The [Prism](https://www.prism.oregonstate.edu/) database has past climate data. Pros: recent years are added quite quickly, supplies daily data. Cons: no CWD, no future projections, not downscaled to topography, download process makes it tedious to download many timepoints.
* The [FlintBCM](https://www.usgs.gov/centers/california-water-science-center/science/basin-characterization-model-bcm) database has downsampled data specific for California. Pros: fine spatial resolution, hydrological variables and CWD available. Cons: .nc files are a bit clunky to access.  Slower to update (but currently extends to 2022).
* The [ClimateNA](https://sites.ualberta.ca/~ahamann/data/climatena.html) database has historical data and climate projections. Pros: many variables, downscaled to topography, GUI available for PC. Cons: longer lag than PRISM for addition of recent years.
* The [Cal-Adapt](https://cal-adapt.org/) database has climate projections.
* The [National Climatic Data Center](https://www.ncdc.noaa.gov/cdo-web/datasets), NCDC, has weather stations that may have daily, and sometimes hourly, temp and precip data.  Pros: better temporal resolution data, Cons: may or may not be a station near desired locations, vary in temporal coverage, clunky interface.  The [mapping tool](https://www.ncei.noaa.gov/maps/daily/) can be useful for exploring locations with data. Data can [searched](https://www.ncdc.noaa.gov/cdo-web/search) by zip code and covers more years than PRISM daily data.

See the [ReadMe on Megan's github climate repo](https://github.com/meganbontrager/climate-data-retrieval/blob/master/README.md) for detailed information on these different data sources.

## Scripts

* Megan has [scripts and info](https://github.com/meganbontrager/climate-data-retrieval) for downloading/formatting data from ClimateNA, Flint, and PRISM
* Sam has [example code](https://github.com/StreptanthusDimensions/strep.pop.HTG/blob/main/Code/CalAdapt.code.R) for downloading data from Cal-Adapt
* Sam's [example code](https://github.com/StreptanthusDimensions/HTG.sp.vs.pops/blob/main/Scripts/climate.space.code.R) for pulling data from Flint files.
* Elena's [example code](https://github.com/esuglia/lassen-phenology/blob/master/scripts/climate_data_wrangling/flint_climate_extraction.R) for pulling data from .asc Flint files (ASCII format)
* John's [code](https://ucdavis.app.box.com/file/1292187714030) for pulling all the data for Flint's .asc files. Uses a combination of Megan and Elena's code and Population data from Sam.
* Sam's updated [version](https://github.com/StreptanthusDimensions/Climate/blob/main/Scripts/Flint_Data_Extraction_from_Box.Rmd) of John's code above to pull data for Flint's .asc files that works with the updated file structure on Box. 

## Precompiled data

* _S. tortuosus_ data for the populations sequenced by JGI [from Megan](https://ucdavis.app.box.com/folder/157471673106)
* Data for populations included in hydrothermal and screenhouse fitness experiments [from Megan](https://ucdavis.box.com/s/gmpbjzprzbswqukbal1gf2e8bxtbykwg).
* [NCDC data](https://ucdavis.app.box.com/folder/163264880953) pulled and compiled in 2017 for STTO life history NSF proposal and used in Gremer et al. 2020 J.Eco.  See NOAA_STTOlocations_raw.xlsx which has a metadata tab for more info.
* Flint data files from 1895-2022 can be found on [Box](https://ucdavis.app.box.com/folder/223623224469).
  * For a data set of compiled climate data for every Dimensions population, use this [file](https://ucdavis.app.box.com/file/1292181646998). Year and Month in file correspond to calendar year.

## Climate Repository

* Scripts to gather data, information about precompiled data, and climate space graphing can now be found in the [Climate GitHub repository](https://github.com/StreptanthusDimensions/Climate)    