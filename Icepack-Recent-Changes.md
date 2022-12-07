# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  7 Dec 2022

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/Icepack/releases): Icepack v1.3.2  (Aug 5, 2022)


**Major Changes**

**Bug fixes**

* Fix bugs in dEdd implementation including missing g/w0/tau calculation after "aerosol in snow" and bug in computation of modal aerosol taer/waer/gaer by fixing multiply of nilyr and nslyr.  **THIS CHANGES ANSWERS for tr_aero and modal aerosols** [#400](https://github.com/CICE-Consortium/Icepack/pull/400)
* Fix bugs in snow grain radius, corrects the magnitude of a parameter controlling wet metamorphosis of snow **THIS CHANGES ANSWERS for snwgrain cases** [#415](https://github.com/CICE-Consortium/Icepack/pull/415)
* Fix brine volume conservation check [#415](https://github.com/CICE-Consortium/Icepack/pull/415)

**Enhancements**

* Refactor computation of g/w0/tau, get rid of use of puny **THIS CHANGES ANSWERS** but preserves climate [#400](https://github.com/CICE-Consortium/Icepack/pull/400)
* Change some constants in dEdd to double precision **THIS COULD CHANGE ANSWER** but preserves climate [#400](https://github.com/CICE-Consortium/Icepack/pull/400)
* Add saltflux_options constant and prognostic [#418](https://github.com/CICE-Consortium/Icepack/pull/418)
* Add argcheck parameter, not yet used [#397](https://github.com/CICE-Consortium/Icepack/pull/397)
* Rename configuration options so all lower case for improved scripts robustness [#397](https://github.com/CICE-Consortium/Icepack/pull/397)
* Clean up unused variables and remove trailing blanks from several files [#397](https://github.com/CICE-Consortium/Icepack/pull/397)
* Port to NCCS machine discover [#398](https://github.com/CICE-Consortium/Icepack/pull/398)
* Add modal tests [#400](https://github.com/CICE-Consortium/Icepack/pull/400)
* Update fsd test length [#414](https://github.com/CICE-Consortium/Icepack/pull/414)
* Force IO unit closing on exit of Icepack to address a bug in MacOSX to ensure output is written fully [#403](https://github.com/CICE-Consortium/Icepack/pull/403)
* Add <tab> checker in source code to Github Actions CI, we don't want tabs in the code [#417](https://github.com/CICE-Consortium/Icepack/pull/417)
* Add warning for wave_spec_type='none' with FSD [#409](https://github.com/CICE-Consortium/Icepack/pull/409)
* Final deprecation of 0-layer thermo and cesm meltponds [#411](https://github.com/CICE-Consortium/Icepack/pull/411)
* Initial deprecation of zsalinity [#413](https://github.com/CICE-Consortium/Icepack/pull/413)
* Remove trailing blank spaces [#419](https://github.com/CICE-Consortium/Icepack/pull/419)

**Documentation**

* Correct Tair documentation in source code [#399](https://github.com/CICE-Consortium/Icepack/pull/399)
* Update FSD documentation [#405](https://github.com/CICE-Consortium/Icepack/pull/405) [#409](https://github.com/CICE-Consortium/Icepack/pull/409)
* Update documentation in general [#406](https://github.com/CICE-Consortium/Icepack/pull/406) [#411](https://github.com/CICE-Consortium/Icepack/pull/411)
* Update interface documentation [#419](https://github.com/CICE-Consortium/Icepack/pull/419)
* Update version to 1.3.4 [#419](https://github.com/CICE-Consortium/Icepack/pull/419)


## 

