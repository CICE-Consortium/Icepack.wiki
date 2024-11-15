# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  15 Nov 2024

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/Icepack/releases): Icepack v1.4.1  (May 20, 2024)

**NOTE: Several public Icepack interfaces have been changed.  This version is not backwards compatible with earlier versions of Icepack.**

**Major Changes**

* BGC update [#497](https://github.com/CICE-Consortium/Icepack/pull/497) (updates BGC physics consistent with E3SM, begins deprecation of skeletal-layer BGC, cleans up interfaces, updates bgc namelist defaults and settings in icepack_in and bgc tracer sizing in set_env files)

**Bug fixes**

* Fix conservation issues in the floe size distribution. **Changes answers in FSD cases.** [#495](https://github.com/CICE-Consortium/Icepack/pull/495)
    * Use initial ice and snow volume values at the beginning of the lateral melt routine to update the snow and ice enthalpy as well other tracers for lateral melting. **Changes answers in all cases.**
    * Move the computation of vi0new_lat (lateral growth from FSD) outside of subroutine fsd_lateral_growth and check that the category new ice volume (vin0new) does not exceed the total vi0new. 
    * Redefine floe_area_c to be precisely halfway between floe_area_l and floe_area_h.
* BGC update [#497](https://github.com/CICE-Consortium/Icepack/pull/497) fixes bug in subroutine snow_redist computation of hsn_new when nslyr=1
* Add a check and abort for negative values in the sqrt in computation of Tin in function calculate_Tin_from_qin. [#502](https://github.com/CICE-Consortium/Icepack/pull/502)

**Enhancements**

* Alternative congelation formulation following Plante et al. 2024 [#494](https://github.com/CICE-Consortium/Icepack/pull/494)
* Make dsnow and dsnown optional in icepack_step_therm1 [#506](https://github.com/CICE-Consortium/Icepack/pull/506)
* Rename two public Icepack subroutines.  Backward compatibility was maintained but we urge users to update their drivers to use the new names.  [#502](https://github.com/CICE-Consortium/Icepack/pull/502)
    * use icepack_therm_shared  , only: icepack_init_thermo => icepack_init_salinity 
    * use icepack_therm_shared  , only: icepack_init_trcr => icepack_init_enthalpy 
* Store static FSD information in Icepack rather than passing it through argument lists; remove fside [#495](https://github.com/CICE-Consortium/Icepack/pull/495)
* Update timeseries script plot fonts and titles, add run_testoutput script [#490](https://github.com/CICE-Consortium/Icepack/pull/490)
* Machine ports [#496](https://github.com/CICE-Consortium/Icepack/pull/496), [#501](https://github.com/CICE-Consortium/Icepack/pull/501), [#502](https://github.com/CICE-Consortium/Icepack/pull/502)

**Documentation**

* Update version number to 1.5.0 [#507](https://github.com/CICE-Consortium/Icepack/pull/507)
* Update documentation for adding a tracer and the tutorial [#493](https://github.com/CICE-Consortium/Icepack/pull/493)
* Update comments associated with floeshape constant attribution and kice [#502](https://github.com/CICE-Consortium/Icepack/pull/502)


## 

