Download [phenological observations](https://github.com/JKI-GDM/fPHASE/blob/master/input/DESCRIPTION_obsgermany_phenology_annual_reporters_crops_historical_en.pdf) from the [DWD Climate Data Centre](https://opendata.dwd.de/climate_environment/CDC/observations_germany/phenology/) (CDC)

## Source
https://github.com/JKI-GDM/PhaseR/blob/master/function/fDownloadPhenObs.R

## Parameters
* PLANT -> DWD [crop type ID](https://github.com/JKI-GDM/fPHASE/blob/master/_input/AvailablePhases.txt)
* URL -> [URL](https://opendata.dwd.de/climate_environment/CDC/observations_germany/phenology/) from where current and historical as well as annual and immediate phenological reports can be downloaded 
* annual=TRUE -> download of annual (TRUE) or immediate reports (FALSE)
* OUT.DIR -> directory of resulting observation data sets
* replace=TRUE -> new observation data sets are replaced by older ones (TRUE) or not (FALSE)

## Output
* [PLANT]_[annual,immediate].txt -> file name of a downloaded annual or immediate observation data set
  - Definition of new column names, which are related to the [phenological observations' description](https://github.com/JKI-GDM/fPHASE/blob/master/input/DESCRIPTION_obsgermany_phenology_annual_reporters_crops_historical_en.pdf)
    - QL -> DWD quality level (Qualitaetsniveau)
    - STATION -> ID of a phenological observation station (Stations_id)
    - YEAR-> year of observation (Referenzjahr)
    - PLANT -> DWD plant code (Objekt_id)
    - PHASE -> DWD phase code (Phase_id)
    - DATE -> date of a beginning phenological phase (Eintrittsdatum)
    - QF -> quality flag (Eintrittsdatum_QB)
    - DOY -> day of the year of a beginning phenological phase (Jultag)