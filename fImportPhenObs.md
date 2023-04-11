Import plant-specific phenological observations as result from the function fDownloadPhenObs()

## Source
https://github.com/JKI-GDM/fPHASE/blob/master/function/fImportPhenObs.R

## Parameters
* IN.DIR -> directory with downloaded phenological observations
* PLANT -> DWD [crop type ID](https://github.com/JKI-GDM/fPHASE/blob/master/input/NamesPlant.txt)
* annual=TRUE -> import of annual (TRUE) or immediate observations (FALSE)

## Output
* [Annual,Immediate]Observations_[PLANT].png -> Plot of yearly phase- and plant-specific observations 
* Data frame object containing plant-specific phenological observations
    - QL -> DWD quality level
    - STATION -> ID of a phenological observation station
    - YEAR-> year of observation
    - PHASE -> DWD [phase ID](https://github.com/JKI-GDM/fPHASE/blob/master/input/NamesPhase.txt)
    - PLANT -> DWD [crop type ID](https://github.com/JKI-GDM/fPHASE/blob/master/input/NamesPlant.txt)
    - DATE -> date of a beginning phenological phase
    - QF -> quality flag
    - DOY -> day of the year of a beginning phenological phase