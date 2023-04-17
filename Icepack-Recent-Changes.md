# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  17 Apr 2023

By:  E. Hunke

[Last numbered release](https://github.com/CICE-Consortium/Icepack/releases): Icepack v1.3.3  (Dec 9, 2022)


**Major Changes**

**Bug fixes**

* Fix bug in snow sublimation in icepack_therm_vertical [#428](https://github.com/CICE-Consortium/Icepack/pull/428).  **This changes answers for snwgrain configurations**.
* Update the fsd lateral heat flux computation and fix bug in the welding scheme. [#424](https://github.com/CICE-Consortium/Icepack/pull/424) **This changes answers for fsd configurations**.
* Fix bug in history file output related to fsd. [#421](https://github.com/CICE-Consortium/Icepack/pull/421).  This does not change model results.
* Fix bug in start time for netCDF history output [#426](https://github.com/CICE-Consortium/Icepack/pull/426).  This does not change model results.
* Add missing use statement in CESMCOUPLED region [#434](https://github.com/CICE-Consortium/Icepack/pull/434).  This does not change model results, but allows it to compile for CESMCOUPLED cases.

**Enhancements**

* Refactor implementation of optional arguments for isotopes, snwgrain, therm1 and therm2 as well as some optional outputs in Icepack public interfaces.  [#423](https://github.com/CICE-Consortium/Icepack/pull/423), [#429](https://github.com/CICE-Consortium/Icepack/pull/429)
* Add support for netCDF restart files, update history and restart format control [#427](https://github.com/CICE-Consortium/Icepack/pull/427)
* Add icepack_chkoptargflag function [#423](https://github.com/CICE-Consortium/Icepack/pull/423)
* Check allocation of snow aging tables better [#428](https://github.com/CICE-Consortium/Icepack/pull/428)
* Clean up some intent statements, clean up public interface declarations [#429](https://github.com/CICE-Consortium/Icepack/pull/429)
* Shift a few left-over print statements to use the icepack warning infrastructure [#424](https://github.com/CICE-Consortium/Icepack/pull/424)
* Add support for netCDF with conda_linux [#425](https://github.com/CICE-Consortium/Icepack/pull/425)
* Update CESM_COUPLED logic in icepack_orbital [#421](https://github.com/CICE-Consortium/Icepack/pull/421)

**Documentation**

* Updated for new namelist or other clarifications [#427](https://github.com/CICE-Consortium/Icepack/pull/427), [#429](https://github.com/CICE-Consortium/Icepack/pull/429)
* Updates needed for compatibility with changes in readthedocs [#432](https://github.com/CICE-Consortium/Icepack/pull/432)


## 

