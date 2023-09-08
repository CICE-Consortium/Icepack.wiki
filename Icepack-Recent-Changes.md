# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  7 Sept 2023

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/Icepack/releases): Icepack v1.3.3  (Dec 9, 2022)


**Major Changes**


**Bug fixes**

* Correct thin ice/snow treatment of enthalpy and other tracers.  [#454](https://github.com/CICE-Consortium/Icepack/pull/454).  **This changes answers in CICE (QC passes) but not Icepack**
* Fix ice area inconsistency under convergence in single column mode [#433](https://github.com/CICE-Consortium/Icepack/pull/433).  **This changes answers in standalone Icepack but not in CICE**.
* Fix bug in snow sublimation in icepack_therm_vertical [#428](https://github.com/CICE-Consortium/Icepack/pull/428).  Fix bug in smicen and smliqn calculation in thermo_vertical [#449](https://github.com/CICE-Consortium/Icepack/pull/449). **This changes answers for snwgrain configurations**.
* Update the FSD lateral heat flux computation and fix bug in the welding scheme. [#424](https://github.com/CICE-Consortium/Icepack/pull/424) [#435](https://github.com/CICE-Consortium/Icepack/pull/435) **This changes answers for FSD configurations**.
* Fix bug in history file output related to FSD. [#421](https://github.com/CICE-Consortium/Icepack/pull/421).  This does not change model results.
* Fix bug in start time for netCDF history output [#426](https://github.com/CICE-Consortium/Icepack/pull/426).  This does not change model results.
* Update hsn_new(1) computation in snow_redist.  This does not change model results.

**Enhancements**

* Update snow physics logic control [#449](https://github.com/CICE-Consortium/Icepack/pull/449)
* Refactor implementation of optional arguments for isotopes, snwgrain, therm1 and therm2 as well as some optional outputs in Icepack public interfaces [#423](https://github.com/CICE-Consortium/Icepack/pull/423), [#429](https://github.com/CICE-Consortium/Icepack/pull/429).  Update FSD arguments, convert them to optional [#440](https://github.com/CICE-Consortium/Icepack/pull/440).  Clean up optional argument attributes and update optional argument documentation [#443](https://github.com/CICE-Consortium/Icepack/pull/443).
* Add icepack_chkoptargflag function [#423](https://github.com/CICE-Consortium/Icepack/pull/423), [#434](https://github.com/CICE-Consortium/Icepack/pull/434)
* Add support for netCDF restart files, update history and restart format control [#427](https://github.com/CICE-Consortium/Icepack/pull/427)
* Deprecate zsalinity [#448](https://github.com/CICE-Consortium/Icepack/pull/448)
* Remove ridging iteration log output [#445](https://github.com/CICE-Consortium/Icepack/pull/445), [#446](https://github.com/CICE-Consortium/Icepack/pull/446)
* Check allocation of snow aging tables better [#428](https://github.com/CICE-Consortium/Icepack/pull/428)
* Clean up some intent statements, clean up public interface declarations [#429](https://github.com/CICE-Consortium/Icepack/pull/429)
* Shift a few left-over print statements to use the icepack warning infrastructure [#424](https://github.com/CICE-Consortium/Icepack/pull/424)
* Add support for netCDF with conda_linux [#425](https://github.com/CICE-Consortium/Icepack/pull/425)
* Update icepack_write_parameters and add call in Icepack [#436](https://github.com/CICE-Consortium/Icepack/pull/436)
* Update ports to Onyx, Derecho, Cheyenne, Chicoma [#442](https://github.com/CICE-Consortium/Icepack/pull/442), [#449](https://github.com/CICE-Consortium/Icepack/pull/449), [#456](https://github.com/CICE-Consortium/Icepack/pull/456)

**Documentation**

* Update version, License, Copyright date [#457](https://github.com/CICE-Consortium/Icepack/pull/457)
* Explicitly turn on pdf generation in readthedocs [#438](https://github.com/CICE-Consortium/Icepack/pull/438)
* Updates needed for compatibility with changes in readthedocs [#432](https://github.com/CICE-Consortium/Icepack/pull/432)
* Update documentation [#427](https://github.com/CICE-Consortium/Icepack/pull/427), [#429](https://github.com/CICE-Consortium/Icepack/pull/429), [#433](https://github.com/CICE-Consortium/Icepack/pull/433), [#435](https://github.com/CICE-Consortium/Icepack/pull/435), [#437](https://github.com/CICE-Consortium/Icepack/pull/437), [#440](https://github.com/CICE-Consortium/Icepack/pull/440), [#443](https://github.com/CICE-Consortium/Icepack/pull/443), [#448](https://github.com/CICE-Consortium/Icepack/pull/448)


## 

