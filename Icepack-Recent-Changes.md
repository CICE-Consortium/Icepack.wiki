# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  9 Oct 2024

By:  E. Hunke

[Last numbered release](https://github.com/CICE-Consortium/Icepack/releases): Icepack v1.4.1  (May 20, 2024)


**Major Changes**

* BGC update [#497](https://github.com/CICE-Consortium/Icepack/pull/497) (updates BGC physics consistent with E3SM, begins deprecation of skeletal-layer BGC, cleans up interfaces, updates bgc namelist defaults and settings in icepack_in and bgc tracer sizing in set_env files)

**Bug fixes**

* BGC update [#497](https://github.com/CICE-Consortium/Icepack/pull/497) fixes bug in subroutine snow_redist computation of hsn_new when nslyr=1

**Enhancements**

* Alternative congelation formulation following Plante et al. 2024 [#494](https://github.com/CICE-Consortium/Icepack/pull/494)
* Update timeseries script plot fonts and titles, add run_testoutput script [#490](https://github.com/CICE-Consortium/Icepack/pull/490)
* Machine ports [#496](https://github.com/CICE-Consortium/Icepack/pull/496), [#501](https://github.com/CICE-Consortium/Icepack/pull/501)

**Documentation**

* Update documentation for adding a tracer and the tutorial [#493](https://github.com/CICE-Consortium/Icepack/pull/493)


## 

