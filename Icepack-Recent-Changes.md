# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  19 June 2023

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/Icepack/releases): Icepack v1.3.3  (Dec 9, 2022)


**Major Changes**


**Bug fixes**

* Fix ice area inconsistency under convergence in single column mode [#433](https://github.com/CICE-Consortium/Icepack/pull/433).  **This changes answers in standalone Icepack, but not in CICE**.
* Fix bug in snow sublimation in icepack_therm_vertical [#428](https://github.com/CICE-Consortium/Icepack/pull/428).  **This changes answers for snwgrain configurations**.
* Update the fsd lateral heat flux computation and fix bug in the welding scheme. [#424](https://github.com/CICE-Consortium/Icepack/pull/424) [#435](https://github.com/CICE-Consortium/Icepack/pull/435) **This changes answers for fsd configurations**.
* Fix bug in history file output related to fsd. [#421](https://github.com/CICE-Consortium/Icepack/pull/421).  This does not change model results.
* Fix bug in start time for netCDF history output [#426](https://github.com/CICE-Consortium/Icepack/pull/426).  This does not change model results.

**Enhancements**

* Refactor implementation of optional arguments for isotopes, snwgrain, therm1 and therm2 as well as some optional outputs in Icepack public interfaces.  [#423](https://github.com/CICE-Consortium/Icepack/pull/423), [#429](https://github.com/CICE-Consortium/Icepack/pull/429)
* Add support for netCDF restart files, update history and restart format control [#427](https://github.com/CICE-Consortium/Icepack/pull/427)
* Add icepack_chkoptargflag function [#423](https://github.com/CICE-Consortium/Icepack/pull/423), [#434](https://github.com/CICE-Consortium/Icepack/pull/434)
* Check allocation of snow aging tables better [#428](https://github.com/CICE-Consortium/Icepack/pull/428)
* Clean up some intent statements, clean up public interface declarations [#429](https://github.com/CICE-Consortium/Icepack/pull/429)
* Shift a few left-over print statements to use the icepack warning infrastructure [#424](https://github.com/CICE-Consortium/Icepack/pull/424)
* Add support for netCDF with conda_linux [#425](https://github.com/CICE-Consortium/Icepack/pull/425)
* Update icepack_write_parameters and add call in Icepack [#436](https://github.com/CICE-Consortium/Icepack/pull/436)

**Documentation**

* Updates for new namelist or other clarifications [#427](https://github.com/CICE-Consortium/Icepack/pull/427), [#429](https://github.com/CICE-Consortium/Icepack/pull/429) [#435](https://github.com/CICE-Consortium/Icepack/pull/435)
* Updates needed for compatibility with changes in readthedocs [#432](https://github.com/CICE-Consortium/Icepack/pull/432), [#437](https://github.com/CICE-Consortium/Icepack/pull/437)


## 

