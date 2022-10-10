# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  9 Oct 2022

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/Icepack/releases): Icepack v1.3.2  (Aug 5, 2022)


**Major Changes**

**Bug fixes**

* Fix bugs in dEdd implementation including missing g/w0/tau calculation after "aerosol in snow" and bug in computation of modal aerosol taer/waer/gaer by fixing multiply of nilyr and nslyr.  **THIS CHANGES ANSWERS for tr_aero and modal aerosols** [#400](https://github.com/CICE-Consortium/Icepack/pull/400)

**Enhancements**

* Refactor computation of g/w0/tau, get rid of use of puny **THIS CHANGES ANSWERS** but preserves climate [#400](https://github.com/CICE-Consortium/Icepack/pull/400)
* Change some constants in dEdd to double precision **THIS COULD CHANGE ANSWER** but preserves climate [#400](https://github.com/CICE-Consortium/Icepack/pull/400)
* Add argcheck parameter, not yet used [#397](https://github.com/CICE-Consortium/Icepack/pull/397)
* Rename configuration options so all lower case for improved scripts robustness [#397](https://github.com/CICE-Consortium/Icepack/pull/397)
* Clean up unused variables and remove trailing blanks from several files [#397](https://github.com/CICE-Consortium/Icepack/pull/397)
* Port to NCCS machine discover [#398](https://github.com/CICE-Consortium/Icepack/pull/398)
* Add modal tests [#400](https://github.com/CICE-Consortium/Icepack/pull/400)
* Force IO unit closing on exit of Icepack to address a bug in MacOSX to ensure output is written fully [#403](https://github.com/CICE-Consortium/Icepack/pull/403)

**Documentation**

* Correct Tair documentation in source code [#399](https://github.com/CICE-Consortium/Icepack/pull/399)


## 

